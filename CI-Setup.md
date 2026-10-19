# GitHub Runners

For basic actions not requiring tools with large installation size or node-locked licenses, GitHub cloud runners are used.

This for example is the case for linting and running simulations (except for coverage).

**TODO** Describe setup.

# AWS Runner

## Reasoning

There are a few things that limit the usage of GitHub cloud runners for Open Logic:

- FPGA Tools installation size
  - GitHub cloud runners only have 30GB/disk, which does not suffice for Vivado alone
- Setup times
  - Installing dozens of GB of tools (even if fitting) takes too long
- Licensing
  - Some tools require a constant NIC ID for licensing reasons - this is not given with GitHub runners

## Solution Summary

To solve above issues, an AWS instance is set-up as self-hosted GitHub actions runner. On this AWS instance, tools like Vivado, Questa and others are pre-installed. 

For cost reasons, the instance is not running all the time. Workflows needing the instance in a first stage use GitHub cloud runners to start the AWS instance and then execute the main work on the AWS instance. When the AWS instance is unused for 10 minutes, it automatically is stopped.

## AWS Instance Setup

### General

The exact type of EC2 instance is of little importance as long as CPU power and RAM are sufficient. A _t3.xlarge_ instance (4 CPUs, 16 GB RAM) is used at the moment but the exact instance type can be configured through a GitHub variable.

More important is the storage volume. A _gp3_ volume with 200 GB is configured. This is sufficient to hold all tools. The _gp3_ volume is created from an AMI image only when needed (the AMI image is configurable through a GitHub variable).

### Remote Access

Inbound rules are set-up to allow _ssh_ (remote console access) and _rdp_ (remote desktop) are set up:

![image](https://github.com/user-attachments/assets/da031b22-4df9-4537-9044-59ddfe931cd0)

Install RDP on the instance.

### GitHub Actions Runner

Install GitHub Actions Runner according to [instructions](https://github.com/open-logic/open-logic/settings/actions/runners/new).

Install the systemd service, start and enable it:

```shell
sudo ./svc.sh install
sudo ./svc.sh start
sudo systemctl enable github.runner.<your-org>.<your-runner>.service
```

To find the exact name of the service, use:

```shell
systemctl list-units --type=service | grep actions.runner
```

Sometimes jobs are not picked up due to the runner being outdated. In that case, update the runner on the EC2 instance and create a new AMI.

```shell
cd ~/actions-runner
sudo ./svc.sh stop
curl -LO https://github.com/actions/runner/releases/download/v2.337.0/actions-runner-linux-x64-2.337.0.tar.gz
tar xzf actions-runner-linux-x64-2.337.0.tar.gz
sudo ./svc.sh start
```

I script was installed to always update to the latest GitHub actions runner version after boot:

```shell
#!/bin/bash
set -euo pipefail
DIR=/home/ubuntu/actions-runner      # adjust
ARCH=linux-x64                       # adjust
cd "$DIR"

LATEST=$(curl -fsSLo /dev/null -w '%{url_effective}' \
  https://github.com/actions/runner/releases/latest | sed 's#.*/v##')
CURRENT=$(cat .installed-version 2>/dev/null || echo none)

if [ "$LATEST" != "$CURRENT" ]; then
  curl -fsSLo /tmp/runner.tgz --max-time 10\
    "https://github.com/actions/runner/releases/download/v${LATEST}/actions-runner-${ARCH}-${LATEST}.tar.gz"
  tar xzf /tmp/runner.tgz -C "$DIR"
  rm -f /tmp/runner.tgz
  echo "$LATEST" > .installed-version
fi
```

It's then hooked up to run before start of the setvice:

```shell
sudo chmod +x /usr/local/bin/runner-update.sh

systemctl list-units 'actions.runner.*'

sudo systemctl edit actions.runner.open-logic-open-logic.aws-runner.service

# In the service file

[Service]
ExecStartPre=
ExecStartPre=-/usr/local/bin/runner-update.sh

# Required to only start service after network is online
[Unit]
TimeoutStartSec=300
Wants=network-online.target
After=network-online.target
```

### Automatic Shutdown

Shutting the AWS instance down from GitHub does not make much sense. There could be multiple jobs queued, if the instance is shut down after the first one completed other jobs may be interrupted in the middle.

Therefore an alarm is set up in AWS to shut down the instance when it is idle for 10 minutes or more. _Idle_ is defined as 4% CPU load or less - this is found to be reliable. If the build runner executes work its CPUs are highly utilized.

![image](https://github.com/user-attachments/assets/fc033d1f-aab3-4d48-87d2-1ffdeefbd380)

The alarm is configured to automatically shut-down the instance:

![image](https://github.com/user-attachments/assets/e4a331ef-bfa9-4cad-b63f-b217f3f6ca2b)

To avoid high billing costs if the CPU utilization does not go down for some reason (e.g. a job in an endless loop), a second alarm is configured to send an e-mail if the instance is running for 3h or more in a row. The e-mail is sent through Amazon SNS to which I registered my e-mail.

![image](https://github.com/user-attachments/assets/e0136cd1-a327-48c6-a9e9-97f37b604a16)

Amazon does not have an _uptime_ metric. Therefore the alarm just fires if _status check_ was OK for 3 hours in a row (which implies the instance is up).

## Authentication

Token based authentication is used because it is simple to use from GitHub runners.

In AWS, a new IAM user must be create for this purposes. This is done under the _Security credential_ entry in the account (top right corner).

![image](https://github.com/user-attachments/assets/e7d438e3-e524-4f09-bddb-dd6e59613024)

The security policy is best added as _inline policy_ to allow to this user only starting and stopping instances:

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "ec2:StartInstances",
                "ec2:StopInstances"
            ],
            "Resource": "arn:aws:ec2:eu-central-1:612153846898:instance/*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "ec2:DescribeInstances"
            ],
            "Resource": "*"
        }
    ]
}
```

Under _Security Credentials_ a new access key can be created:

![image](https://github.com/user-attachments/assets/5cb11763-4c10-4fd3-9544-ecabe6cd0ff9)

Select the option below. Amazon does print a warning because tokens are a legacy authorization - but still they are most usable for CI purposes.

![image](https://github.com/user-attachments/assets/206f4001-0491-45f1-b5b4-9f558b6c3ce5)


## Local Tool Installation

Tools are installed on the AWS instance normally. It is easiest to log-in to the instance through RDP (use a client like _Remmina_) and execute the installers normally.

The tricky bit is to let GitHub actions use those tools. Normally GitHub runners shall come up _clean_ (with as little dependencies to the host system as possible) and therefore the GitHub runner hides things like the PATH variable from jobs. Even setting it in _etc/environment_ of in the systemd service environment does not work - they are then visible to the actions runner service but not to jobs.

What was found to work is to create as script that exports all environment variables and point to that script by an environment variable _LOCAL_TOOLS_ for the runner service and then execute this script in each step of the job YAML before accessing tools.

The variable is edited using:

```shell
sudo systemctl edit actions.runner.open-logic-open-logic.AWS-BUILD.service
```

Then use something like:
```
[Service]
Environment="LOCAL_TOOLS=/home/ubuntu/Programs/setup.sh"
```

To make use of the variable, source it **in every step** before using local tools.

```
      # Step
      - name: Run local Vivado
        run: |
          source $LOCAL_TOOLS
          vivado --version

```

### Tool Licenses

Tool licenses are running on fixed NIC addresses. For every NIC address an ENI was created on AWS - those ENIs are then attached to the instance when it is created, so the licenses work. The licenses themselves are in an AWS S3 bucket and copied to the file-system by the $LOCAL_Tools script.

ENI Interfaces:

![image](https://github.com/user-attachments/assets/0792935e-2744-4106-9301-f2da6b17467c)

The S3 bucket is names: `olo-build-licenses-612153846898-eu-central-1-an`

For allowing access, the following things are needed:

**IAM role:** `olo-build-s3-iam`

**IAM Policy:** `olo-build-s3-read-policy`

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:ListBucket"
            ],
            "Resource": [
                "arn:aws:s3:::olo-build-licenses-612153846898-eu-central-1-an",
                "arn:aws:s3:::olo-build-licenses-612153846898-eu-central-1-an/*"
            ]
        }
    ]
}
```

**Inline policy** for the `olo-instance-control` IAM user

```
{
	"Version": "2012-10-17",
	"Statement": [
		{
			"Effect": "Allow",
			"Action": "iam:PassRole",
			"Resource": "arn:aws:iam::612153846898:role/olo-build-s3-iam"
		}
	]
}
```






### GitHub Workflows

A GitHub action to start an AWS instance is contained in Open Logic _.github/actions/start-aws-instance/action.yml_.

The instance takes as input all information it requires:¨

- instance ID to start
- AWS region
- AWS Key (see [Authentication](#Authentication))
- AWS secret (see [Authentication](#Authentication))

GitHub workflows using the AWS instance must at least contain two jobs.

The first job runs on a GitHub cloud runner and simply starts the AWS instance using the action described above.

```
#Jobs  
jobs:
  start-instance:
    runs-on: ubuntu-latest
    steps:
      #General Setup
      - name: Checkout actions
        uses: actions/checkout@v4
      #Start AWS Instance
      - name: Start Instance
        uses: ./.github/actions/start-aws-instance
        with:
          instance_id: i-08d60c6d6d93c636b
          region: eu-central-1
          aws_secret_access_key: ${{ secrets.AWS_SECRET }}
          aws_access_key_id: ${{ secrets.AWS_KEY }}
```

The second job is then executed on the AWS instance and actually executes the work. Note the path setup in the second step (described earlier in this document).

```
#Jobs  
jobs:
  start-instance:
    ...

  do-something:
    runs-on: [self-hosted, aws]
    needs: start-instance
    steps:
      # Checkout the repository
      - name: Checkout repo
        uses: actions/checkout@v4
        with:
          submodules: true
      # Placeholder
      - name: Do work
        run: |
          source $LOCAL_TOOLS
          cd ./doc/tutorials/VivadoTutorial/Files
          vivado -mode batch -source scripted_build.tcl
```









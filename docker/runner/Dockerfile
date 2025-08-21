FROM --platform=linux/x86-64 ubuntu:18.04

# Set the GitHub runner version
ARG RUNNER_VERSION="2.328.0"

# Update packages
RUN apt-get update -y && apt-get upgrade -y

# Add a user
RUN useradd -m docker

# Install dependecies
RUN DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
    libc6 \
    curl jq build-essential libssl-dev libffi-dev python3 python3-venv python3-dev python3-pip

# Go into home directory then download github runner binaries and extract them.
RUN cd /home/docker && mkdir actions-runner && cd actions-runner \
    && curl -O -L https://github.com/actions/runner/releases/download/v${RUNNER_VERSION}/actions-runner-linux-x64-${RUNNER_VERSION}.tar.gz \
    && tar xzf ./actions-runner-linux-x64-${RUNNER_VERSION}.tar.gz

# Install additional dependencies
RUN chown -R docker ~docker && /home/docker/actions-runner/bin/installdependencies.sh

# Copy the start.sh script file.
COPY start.sh start.sh

# Make the script executable
RUN chmod +x start.sh

USER docker

ENTRYPOINT ["./start.sh"]

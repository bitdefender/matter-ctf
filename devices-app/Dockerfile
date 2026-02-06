# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
# distributed with this work for additional information
# regarding copyright ownership.  The ASF licenses this file
# to you under the Apache License, Version 2.0 (the
# "License"); you may not use this file except in compliance
# with the License.  You may obtain a copy of the License at
#
#   http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing,
# software distributed under the License is distributed on an
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
# KIND, either express or implied.  See the License for the
# specific language governing permissions and limitations
# under the License.

################ Build target ################

# Using Debian 13 as base image because connectedhomeip commit
# 80b4fe1fdf309d1f812885315fe1e31bd499b5b4 does not build cleanly
# with Debian 11.
FROM debian:13-slim AS build

ENV CHIP_DEVICES="dishwasher lighting lock"

# Installing prerequisites on Linux:
# https://project-chip.github.io/connectedhomeip-doc/guides/BUILDING.html#installing-prerequisites-on-linux
RUN export DEBIAN_FRONTEND=noninteractive && \
    apt-get update && \
    apt-get install -y --no-install-recommends \
        git gcc g++ pkg-config cmake libssl-dev libdbus-1-dev \
        libglib2.0-dev libavahi-client-dev ninja-build python3-venv python3-dev \
        python3-pip unzip libgirepository1.0-dev libcairo2-dev libreadline-dev \
        default-jre \
        curl && \
    apt-get clean && \
    rm -rf /tmp/* /var/lib/apt/lists/* /var/tmp/*

WORKDIR /opt

COPY patches /tmp/patches

# The connectedhomeip scripts/activate.sh file is Bash specific,
# but lacks shebang. For this reason the default Debian Dash
# non-interactive shell cannot be used and must be changed to Bash.
SHELL ["/bin/bash", "-c"]

# Number of jobs to pass to ninja
ARG JOBS

# Build the required connectedhomeip example devices with user
# patches and strip the resulting binaries. Extract the required
# runtime package dependency list by enumerating the linked shared
# libraries and their corresponding package name.
RUN set -e && \
    mkdir devices-app && \
    git clone --depth=1 https://github.com/project-chip/connectedhomeip.git && \
    cd connectedhomeip && \
    git fetch --depth=1 origin 80b4fe1fdf309d1f812885315fe1e31bd499b5b4 && \
    git checkout 80b4fe1fdf309d1f812885315fe1e31bd499b5b4 && \
    ./scripts/checkout_submodules.py --shallow --platform linux && \
    for p in $(ls /tmp/patches/*.patch | sort); do \
        echo "Applying $p" && git apply "$p"; \
    done && \
    . scripts/activate.sh && \
    for d in $CHIP_DEVICES; do \
        gn gen --check --root=examples/$d-app/linux out/$d && \
        ninja ${JOBS:+-j "$JOBS"} -C out/$d && \
        strip -o /opt/devices-app/chip-$d-app out/$d/chip-$d-app; \
    done && \
    cd /opt/devices-app && \
    for d in $CHIP_DEVICES; do \
        readelf -d chip-$d-app | awk -F'[][]' '/NEEDED/{print "*"$2}' | \
            xargs -n1 dpkg -S | grep -v 'diversion by' | cut -d: -f1 >> /tmp/packages.txt; \
    done && \
    sort -u /tmp/packages.txt > packages.txt

################ Release target ################

FROM debian:13-slim AS release

WORKDIR /opt/devices-app

COPY kvs .
COPY --from=build /opt/devices-app .

# Install the required packages for the final devices-app binaries
RUN export DEBIAN_FRONTEND=noninteractive && \
    apt-get update && \
    apt-get install -y --no-install-recommends $(cat packages.txt) && \
    apt-get clean && \
    rm -rf /tmp/* /var/lib/apt/lists/* /var/tmp/* && \
    rm -rf packages.txt

CMD ["/bin/bash"]

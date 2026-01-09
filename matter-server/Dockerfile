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

FROM ghcr.io/home-assistant-libs/python-matter-server:8.1

RUN export DEBIAN_FRONTEND=noninteractive && \
    apt-get update && \
    apt-get install -y --no-install-recommends patch

COPY patches /tmp/patches

RUN set -e && \
    cd $(python -c 'import site; print(site.getsitepackages()[0])') && \
    cd matter_server && \
    for p in $(ls /tmp/patches/*.patch | sort); do \
        echo "Applying $p" && patch -F0 -p1 < $p; \
    done && \
    echo "Removing Python cache files..." && \
    find . -type d -name '__pycache__' -exec rm -rf {} + && \
    find . -type f -name '*.py[co]' -delete && \
    echo "Regenerating Python bytecode..." && \
    python -m compileall -q .

RUN export DEBIAN_FRONTEND=noninteractive && \
    apt-get purge -y --auto-remove patch && \
    apt-get clean && \
    rm -rf /tmp/* /var/lib/apt/lists/* /var/tmp/*

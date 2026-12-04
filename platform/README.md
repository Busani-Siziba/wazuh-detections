# platform/

Phase 4 fills this folder. It is not included here because it must be a copy of the
official wazuh-docker `single-node` folder at the exact release you pin:

    git clone --depth 1 -b v4.14.11 https://github.com/wazuh/wazuh-docker.git /tmp/wazuh-docker
    cp -r /tmp/wazuh-docker/single-node/. platform/
    echo "4.14.11" > platform/VERSION

Then apply the Phase 4 changes: indexer heap (OPENSEARCH_JAVA_OPTS=-Xms2g -Xmx2g),
ports bound to 127.0.0.1 or ${AGENT_BIND_IP}, enrollment password, logall_json,
and passwords moved to platform/.env (ignored by Git).

`platform/VERSION` is required: the CI pipelines read it so the test manager always
matches the production version.

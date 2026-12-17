FROM node:22-slim

RUN apt-get update && apt-get install -y --no-install-recommends \
    git ripgrep ca-certificates \
    && rm -rf /var/lib/apt/lists/*

ARG NODE_DISABLE_COMPILE_CACHE=1
ARG CODEX_VERSION
RUN --mount=type=bind,source=codex,target=/tmp/agent-box-codex \
    if [ -n "$CODEX_VERSION" ]; then \
        npm install -g --prefix /opt/codex "@openai/codex@${CODEX_VERSION}" \
        && install -m 755 /tmp/agent-box-codex /usr/local/bin/codex \
        && npm cache clean --force; \
    fi

ARG PI_VERSION
RUN if [ -n "$PI_VERSION" ]; then \
        npm install -g --ignore-scripts "@earendil-works/pi-coding-agent@${PI_VERSION}" \
        && npm cache clean --force; \
    fi

ARG CLAUDE_VERSION
RUN if [ -n "$CLAUDE_VERSION" ]; then \
        npm install -g "@anthropic-ai/claude-code@${CLAUDE_VERSION}" \
        && npm cache clean --force; \
    fi

ARG HOST_UID=501
ARG AGENT_BOX_USER=dev
RUN if [ "$AGENT_BOX_USER" != node ]; then \
        usermod -l "$AGENT_BOX_USER" -d "/home/$AGENT_BOX_USER" -m node \
        && groupmod -n "$AGENT_BOX_USER" node; \
    fi \
    && usermod -u "$HOST_UID" -s /bin/bash "$AGENT_BOX_USER" \
    && install -d -o "$AGENT_BOX_USER" -g "$AGENT_BOX_USER" /workspace

ENV HOME=/home/${AGENT_BOX_USER}
USER ${AGENT_BOX_USER}
WORKDIR /workspace
CMD ["sleep", "infinity"]

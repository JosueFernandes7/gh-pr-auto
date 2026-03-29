FROM mcr.microsoft.com/devcontainers/python:3.12

# Fish shell
RUN apt-get update && apt-get install -y fish \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# uv — gerenciador de pacotes Python moderno
RUN curl -LsSf https://astral.sh/uv/install.sh | sh \
    && mv /root/.local/bin/uv /usr/local/bin/uv \
    && mv /root/.local/bin/uvx /usr/local/bin/uvx

# Define Fish como shell padrão do usuário vscode
RUN chsh -s /usr/bin/fish vscode

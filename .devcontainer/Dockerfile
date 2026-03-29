FROM mcr.microsoft.com/devcontainers/python:3.12

# Fish shell
RUN apt-get update && apt-get install -y fish && apt-get clean

# uv — gerenciador de pacotes Python moderno
RUN curl -LsSf https://astral.sh/uv/install.sh | sh
ENV PATH="/root/.local/bin:$PATH"

# Define Fish como shell padrão do usuário vscode
RUN chsh -s /usr/bin/fish vscode

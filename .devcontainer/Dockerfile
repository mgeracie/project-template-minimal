FROM mcr.microsoft.com/devcontainers/python:3.12-bookworm

RUN apt-get update && \
    curl -fsS -proto "=https" https://deb.nodesource.com/setup_lts.x | bash && \
    apt-get install -y --no-install-recommends gnupg nodejs openjdk-17-jre-headless && \
    rm -rf /var/lib/apt/lists/* && \
    pip install --no-cache-dir --upgrade pip

# Set JAVA_HOME to the distribution default
ENV JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
ENV PATH="${JAVA_HOME}/bin:${PATH}"

# Create a non-root user for security compliance
RUN groupadd -r devuser && useradd -r -g devuser devuser

# Copy startup scripts and source them on every shell startup
COPY scripts/ /tmp/scripts/
RUN chmod +x /tmp/scripts/*.sh && \
    mkdir -p /home/devuser && \
    echo '\n# Source devcontainer setup scripts' >> /home/devuser/.bashrc && \
    echo 'for script in /tmp/scripts/*.sh; do source "$script"; done' >> /home/devuser/.bashrc && \
    chown -R devuser:devuser /home/devuser /tmp/scripts

# Switch to non-root user
USER devuser
WORKDIR /home/devuser
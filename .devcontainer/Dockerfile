FROM python:3.12-bookworm

RUN apt-get update && \
    curl -fsSL https://deb.nodesource.com/setup_lts.x | bash && \
    apt-get install -y --no-install-recommends openjdk-17-jre-headless gnupg nodejs && \
    rm -rf /var/lib/apt/lists/* && \
    pip install --no-cache-dir --upgrade pip

# Set JAVA_HOME to the distribution default
ENV JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
ENV PATH="${JAVA_HOME}/bin:${PATH}"
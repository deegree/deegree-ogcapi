# This file is available under the following license:
# under LGPL 2.1 (LICENSE.TXT) Copyright 2020 Torsten Friebe <tfr@users.sourceforge.net>
ARG TOMCAT_VERSION=10.1
FROM tomcat:${TOMCAT_VERSION}-jdk17-temurin-resolute

# Fail fast if any command in a pipeline fails.
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# add build info labels that can be set on build
# see also https://github.com/opencontainers/image-spec/blob/master/annotations.md
ARG DEEGREE_VERSION=2.0.10
ARG DIALECT=all
ARG BUILD_DATE
ARG VCS_REF
ARG VCS_URL

# API key to use; if empty will not change API key
ENV DEEGREE_API_KEY=
ENV DEEGREE_WORKSPACE_ROOT=/root/.deegree
ENV LANG=en_US.UTF-8

LABEL maintainer="deegree TMC <tmc@deegree.org>" \
  org.opencontainers.image.title="deegree ogcapi" \
  org.opencontainers.image.description="Official deegree ogcapi container image" \
  org.opencontainers.image.created="${BUILD_DATE}" \
  org.opencontainers.image.source="${VCS_URL}" \
  org.opencontainers.image.revision="${VCS_REF}" \
  org.opencontainers.image.version="${DEEGREE_VERSION}" \
  org.opencontainers.image.licenses="LGPL-2.1-only"

# add deegree OGCAPI webapp
RUN curl https://repo.deegree.org/content/repositories/public/org/deegree/deegree-ogcapi-webapp-${DIALECT}/${DEEGREE_VERSION}/deegree-ogcapi-webapp-${DIALECT}-${DEEGREE_VERSION}.war -o /tmp/deegree-ogcapi.war

RUN mkdir /usr/local/tomcat/webapps/deegree-ogcapi && \
    cd /usr/local/tomcat/webapps/deegree-ogcapi && \
    jar -xf /tmp/deegree-ogcapi.war && \
    rm /tmp/deegree-ogcapi.war

# Harden Tomcat: remove unused default applications, disable the shutdown port
RUN set -eux; \
    rm -rf "${CATALINA_HOME}/webapps.dist"; \
    sed -i 's/port="8005" shutdown="SHUTDOWN"/port="-1" shutdown="SHUTDOWN"/' \
        "${CATALINA_HOME}/conf/server.xml";

# health check (get dataset list)
HEALTHCHECK \
  --interval=60s \
  --timeout=15s \
  --start-period=2m \
  --retries=3 \
  CMD curl --fail "http://localhost:8080/deegree-ogcapi/datasets" || exit 1

# tomcat port
EXPOSE 8080

# apply apikey and run tomcat
CMD ([ -z "$DEEGREE_API_KEY" ] || (echo $DEEGREE_API_KEY > $DEEGREE_WORKSPACE_ROOT/config.apikey)) \
  && /usr/local/tomcat/bin/catalina.sh run
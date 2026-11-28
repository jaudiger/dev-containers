###
### Python With Requirements File Image
###
FROM fedora-python-base-image:latest

# Install packages
ARG ADDITIONAL_PACKAGES=""
RUN [[ ! -z "${ADDITIONAL_PACKAGES}" ]] \
    && (sudo dnf install -y ${ADDITIONAL_PACKAGES} \
        && sudo dnf clean all) \
    || true

# Add requirements
ARG REQUIREMENTS_FILE=requirements.txt
RUN --mount=type=bind,source=${REQUIREMENTS_FILE},target=/tmp/requirements.txt \
    python -m pip install --no-cache-dir --user -r /tmp/requirements.txt

FROM ubuntu:24.04
LABEL maintainer="Josh.5 <jsunnex@gmail.com>"

# Env variables
ENV \
    LIBVA_DRIVERS_PATH="/usr/lib/x86_64-linux-gnu/dri" \
    NVIDIA_DRIVER_CAPABILITIES="compute,video,utility" \
    NVIDIA_VISIBLE_DEVICES="all"


# Install the runtime dependencies
#
# fetch_gpg_key downloads a GPG public key and dearmors it into the given
# keyring path. Transient download failures are retried up to five times.
# The build fails if the key cannot be fetched or is not valid OpenPGP data.
RUN \
    fetch_gpg_key() { \
        key_url="$1"; \
        key_output="$2"; \
        key_attempt=1; \
        while [ "${key_attempt}" -le 5 ]; do \
            if wget -qO - "${key_url}" | gpg --dearmor --output "${key_output}" && [ -s "${key_output}" ]; then \
                return 0; \
            fi; \
            rm -f "${key_output}"; \
            key_attempt=$((key_attempt + 1)); \
            sleep 5; \
        done; \
        echo "**** ERROR: Failed to fetch GPG key from ${key_url} after 5 attempts ****" >&2; \
        return 1; \
    } \
    && echo "**** Configure APT ****" \
        && export DEBIAN_FRONTEND=noninteractive \
    && \
    echo "**** Install build dependencies requirements ****" \
        && apt-get update \
        && apt-get install -y \
            autoconf \
            automake \
            build-essential \
            ca-certificates \
            cmake \
            curl \
            g++ \
            git \
            gnupg \
            gosu \
            gzip \
            libaom-dev \
            libass-dev \
            libdav1d-dev \
            libdrm-dev \
            libfdk-aac-dev \
            libfontconfig1-dev \
            libfreetype6-dev \
            libmp3lame-dev \
            libnuma-dev \
            libopus-dev \
            libssl-dev \
            libsvtav1-dev \
            libtool \
            libv4l-dev \
            libva-dev \
            libvorbis-dev \
            libvpx-dev \
            libx264-dev \
            libx265-dev \
            make \
            meson \
            nasm \
            ninja-build \
            pkg-config \
            tar \
            wget \
            xz-utils \
            yasm \
    && \
    echo "**** Install runtime packages ****" \
        && apt-get install -y \
            libexpat1 \
            libglib2.0-0 \
            libgomp1 \
            libharfbuzz0b \
            libmediainfo0v5 \
            libv4l-0 \
            libx11-6 \
            libxcb1 \
            libxext6 \
            libxml2 \
    && \
    echo "**** Install all available Video Acceleration API packages ****" \
        # va-driver-all: 
        #   A meta-package for installing all available Video Acceleration API (VAAPI) drivers. Includes packages like:
        #       - i965-va-driver
        #       - intel-media-va-driver
        #       - mesa-va-drivers
        #       - libdrm2
        #       - etc
        && apt-get install -y \
            va-driver-all \
    && \
    echo "**** Install all available Vulkan API packages ****" \
        && apt-get install -y \
            libvulkan1 \
            mesa-vulkan-drivers \
            vulkan-tools \
    && \
    echo "**** Install arch specific packages for $(uname -m) ****" \
        && sleep 2 \
        && \
        if uname -m | grep -q x86; then \
            echo "**** Add Intel Graphics repository ****" \
                && . /etc/os-release \
                && INTEL_GPU_CODENAME="${VERSION_CODENAME:-noble}" \
                && rm -f /etc/apt/sources.list.d/intel-gpu-*.list \
                && fetch_gpg_key "https://repositories.intel.com/gpu/intel-graphics.key" "/usr/share/keyrings/intel-graphics.gpg" \
                && echo "deb [arch=amd64,i386 signed-by=/usr/share/keyrings/intel-graphics.gpg] https://repositories.intel.com/gpu/ubuntu ${INTEL_GPU_CODENAME} client" | tee /etc/apt/sources.list.d/intel-gpu.list \
            && \
            echo "**** Install Intel Media Drivers ****" \
                && apt-get update \
                # intel-media-va-driver-non-free:
                #   This is the primary driver for Intel's Video Acceleration API on Linux, which provides support for video encoding and decoding on Intel graphics hardware.
                # libigdgmm12:
                #   A part of the Intel Graphics Memory Management Library, which is used for managing graphics memory in an efficient and optimized way on Intel GPUs.
                # libmfx1:
                #   This is a library for Intel Media SDK runtime. It is necessary for applications that use Intel Quick Sync Video technology.
                # libmfxgen1:
                #   Similar to libmfx1, it's a part of the Intel Media SDK.
                # libva-drm2 and libva2:
                #   These are additional libraries needed for VAAPI to interface with the Direct Rendering Manager (DRM) and to provide the main API for VAAPI.
                # libvpl-dev:
                #   Development headers required when building the custom FFmpeg inside the container. On Ubuntu 24.04 this dev package is available for x86, but not arm64.
                # libvpl2:
                #   This is the successor to the Media SDK and provides a library for video processing.
                && apt-get install -y \
                    intel-media-va-driver-non-free \
                    libigdgmm12 \
                    libmfx1 \
                    libmfxgen1 \
                    libva-drm2 \
                    libva2 \
                    libvpl-dev \
                    libvpl2 \
            && \
            echo ; \
        fi \
    && \
    echo "**** Install hardware info tools packages ****" \
        # hwinfo:
        #   A hardware identification system that provides detailed information about all the hardware components of a computer.
        # vainfo:
        #   This utility displays information about the VAAPI capabilities of your hardware.
        && apt-get install -y \
            hwinfo \
            vainfo \
    && \
    echo "**** Section cleanup ****" \
        && apt-get clean autoclean -y \
        && apt-get autoremove -y \
        && rm -rf \
            /var/lib/apt/lists/* \
            /var/tmp/* \
            /tmp/*

# Install commonly used command line tools
ARG JELLYFIN_FFMPEG_VERSION="7"
ARG BTBN_FFMPEG_RELEASE="autobuild-2026-06-30-13-34"
ARG BTBN_FFMPEG_VERSION="8"
ARG NODE_MAJOR="22"
#
# fetch_gpg_key downloads a GPG public key and dearmors it into the given
# keyring path. Transient download failures are retried up to five times.
# The build fails if the key cannot be fetched or is not valid OpenPGP data.
RUN \
    fetch_gpg_key() { \
        key_url="$1"; \
        key_output="$2"; \
        key_attempt=1; \
        while [ "${key_attempt}" -le 5 ]; do \
            if wget -qO - "${key_url}" | gpg --dearmor --output "${key_output}" && [ -s "${key_output}" ]; then \
                return 0; \
            fi; \
            rm -f "${key_output}"; \
            key_attempt=$((key_attempt + 1)); \
            sleep 5; \
        done; \
        echo "**** ERROR: Failed to fetch GPG key from ${key_url} after 5 attempts ****" >&2; \
        return 1; \
    } \
    && echo "**** Configure APT ****" \
        && export DEBIAN_FRONTEND=noninteractive \
        && . /etc/os-release \
        && JELLYFIN_CODENAME="${VERSION_CODENAME:-noble}" \
    && \
    echo "**** Install FFmpeg for $(uname -m) ****" \
        && sleep 2 \
        && apt-get update \
        && \
        if uname -m | grep -q x86; then \
            echo "**** Add Jellyfin repository ****" \
                && fetch_gpg_key "https://repo.jellyfin.org/jellyfin_team.gpg.key" "/usr/share/keyrings/jellyfin_team.gpg" \
                && echo "deb [arch=$( dpkg --print-architecture ) signed-by=/usr/share/keyrings/jellyfin_team.gpg] https://repo.jellyfin.org/ubuntu ${JELLYFIN_CODENAME} main" | tee /etc/apt/sources.list.d/jellyfin.list \
            && \
            echo "**** Install jellyfin-ffmpeg and linked 3rd party libs ****" \
                && apt-get update \
                && apt-get install --no-install-recommends --no-install-suggests -y \
                    openssl \
                    locales \
                && apt-get install -y \
                    jellyfin-ffmpeg${JELLYFIN_FFMPEG_VERSION} \
                && ln -s /usr/lib/jellyfin-ffmpeg/ffmpeg /usr/local/bin/ffmpeg \
                && ln -s /usr/lib/jellyfin-ffmpeg/ffprobe /usr/local/bin/ffprobe \
            && \
            echo "**** Install BtbN FFmpeg GPL build ****" \
                && mkdir -p /usr/lib/btbn-ffmpeg \
                && BTBN_FFMPEG_ASSET_URL="$(curl -fsSL "https://api.github.com/repos/BtbN/FFmpeg-Builds/releases/tags/${BTBN_FFMPEG_RELEASE}" | grep -oE "https://[^[:space:]\\\"]*linux64-gpl-${BTBN_FFMPEG_VERSION}(\\.[0-9]+)*\\.tar\\.xz" | head -n1)" \
                && if [ -n "${BTBN_FFMPEG_ASSET_URL}" ]; then \
                    wget -qO /tmp/btbn-ffmpeg.tar.xz "${BTBN_FFMPEG_ASSET_URL}" \
                    && tar -xJf /tmp/btbn-ffmpeg.tar.xz -C /usr/lib/btbn-ffmpeg --strip-components=1 \
                    && rm -f /tmp/btbn-ffmpeg.tar.xz; \
                else \
                    echo "**** BtbN FFmpeg GPL ${BTBN_FFMPEG_VERSION} build not found for ${BTBN_FFMPEG_RELEASE}; continuing with jellyfin-ffmpeg only ****"; \
                fi \
            && \
            echo ; \
        fi \
        && \
        if uname -m | grep -q aarch64; then \
            echo "**** Add Jellyfin repository ****" \
                && fetch_gpg_key "https://repo.jellyfin.org/jellyfin_team.gpg.key" "/usr/share/keyrings/jellyfin_team.gpg" \
                && echo "deb [arch=$( dpkg --print-architecture ) signed-by=/usr/share/keyrings/jellyfin_team.gpg] https://repo.jellyfin.org/ubuntu ${JELLYFIN_CODENAME} main" | tee /etc/apt/sources.list.d/jellyfin.list \
            && \
            echo "**** Install jellyfin-ffmpeg and linked 3rd party libs ****" \
                && apt-get update \
                && apt-get install --no-install-recommends --no-install-suggests -y \
                    locales \
                    libssl-dev \
                    libfontconfig1 \
                    libfreetype6 \
                    libomxil-bellagio0 \
                    libomxil-bellagio-bin \
                && apt-get install -y \
                    jellyfin-ffmpeg${JELLYFIN_FFMPEG_VERSION} \
                && ln -s /usr/lib/jellyfin-ffmpeg/ffmpeg /usr/local/bin/ffmpeg \
                && ln -s /usr/lib/jellyfin-ffmpeg/ffprobe /usr/local/bin/ffprobe \
            && \
            echo "**** Install BtbN FFmpeg GPL build ****" \
                && mkdir -p /usr/lib/btbn-ffmpeg \
                && BTBN_FFMPEG_ASSET_URL="$(curl -fsSL "https://api.github.com/repos/BtbN/FFmpeg-Builds/releases/tags/${BTBN_FFMPEG_RELEASE}" | grep -oE "https://[^[:space:]\\\"]*linuxarm64-gpl-${BTBN_FFMPEG_VERSION}(\\.[0-9]+)*\\.tar\\.xz" | head -n1)" \
                && if [ -n "${BTBN_FFMPEG_ASSET_URL}" ]; then \
                    wget -qO /tmp/btbn-ffmpeg.tar.xz "${BTBN_FFMPEG_ASSET_URL}" \
                    && tar -xJf /tmp/btbn-ffmpeg.tar.xz -C /usr/lib/btbn-ffmpeg --strip-components=1 \
                    && rm -f /tmp/btbn-ffmpeg.tar.xz; \
                else \
                    echo "**** BtbN FFmpeg GPL ${BTBN_FFMPEG_VERSION} build not found for ${BTBN_FFMPEG_RELEASE}; continuing with jellyfin-ffmpeg only ****"; \
                fi \
            && \
            echo ; \
        fi \
    && \
    echo "**** Install startup script requirements ****" \
        && apt-get install -y \
            git \
            jq \
            nano \
            sqlite3 \
    && \
    echo "**** Add NodeJS repository ****" \
        && fetch_gpg_key "https://deb.nodesource.com/gpgkey/nodesource-repo.gpg.key" "/usr/share/keyrings/nodesource.gpg" \
        && echo "deb [signed-by=/usr/share/keyrings/nodesource.gpg] https://deb.nodesource.com/node_$NODE_MAJOR.x nodistro main" | tee /etc/apt/sources.list.d/nodesource.list \
    && \
    echo "**** Install NodeJS for $(uname -m) ****" \
        && apt-get update \
        && apt-get install -y \
            nodejs \
    && \
    echo "**** Install exiftool for $(uname -m) ****" \
        && apt-get install -y \
            libimage-exiftool-perl \
    && \
    echo "**** Section cleanup ****" \
        && apt-get clean autoclean -y \
        && apt-get autoremove -y \
        && rm -rf \
            /var/lib/apt/lists/* \
            /var/tmp/* \
            /tmp/*


# Add pip requirements
COPY /requirements.txt /tmp/requirements.txt


# Install Unmanic python dependencies.
RUN \
    echo "**** Configure APT ****" \
        && export DEBIAN_FRONTEND=noninteractive \
    && \
    echo "**** Install Unmanic application dependencies ****" \
        && sleep 2 \
        && \
        echo "**** Update sources ****" \
            && apt-get update \
        && \
        echo "**** Install python ****" \
            && apt-get install -y --no-install-recommends \
                grc \
                gcc \
                python3 \
                python3-dev \
                python3-pip \
                python3-venv \
                python3-setuptools \
                unzip \
        && \
        echo "**** Create virtual environment ****" \
            && python3 -m venv /opt/venv \
        && \
        echo "**** Configure pip packages constraint and update python package tools ****" \
            && mkdir -p /etc/pip \
            && printf 'setuptools<81\n' > /etc/pip/setuptools-constraint.txt \
            && printf '[global]\nconstraint=/etc/pip/setuptools-constraint.txt\n' > /etc/pip.conf \
            && /opt/venv/bin/pip install --no-cache-dir --upgrade \
                pip \
                setuptools \
                uv \
                wheel \
        && \
        echo "**** Install pip packages into virtualenv ****" \
            && /opt/venv/bin/pip install --no-cache-dir -r /tmp/requirements.txt \
    && \
    echo "**** Section cleanup ****" \
        && apt-get clean autoclean -y \
        && apt-get autoremove -y \
        && rm -rf \
            /var/lib/apt/lists/* \
            /var/tmp/* \
            /tmp/*


# Prepare default home directory for runtime user
RUN \
    echo "**** Prepare /config home directory ****" \
        && mkdir -p \
            /app \
            /config \
            /tmp/unmanic \
        && chown 1000:1000 \
            /app \
            /config \
            /tmp/unmanic
ENV HOME_DIR="/config"


# Install pre-built Unmanic wheel
# Must first run `python3 ./setup.py bdist_wheel` on host to build package
COPY /dist/ /src/
ENV VIRTUAL_ENV=/opt/venv
RUN \
    echo "**** Install Unmanic ****" \
        && sleep 2 \
        && \
        echo "**** Install unmanic from pre-built wheel ****" \
            && ls -l /src/ \
            && "${VIRTUAL_ENV:?}"/bin/pip install --no-cache-dir /src/*.whl \
        && \
        echo "**** Make default paths for unmanic library ****" \
            && mkdir -p /library


# Purge dev packages from final image
RUN \
    echo "**** Purge build-only dependencies ****" \
        && export DEBIAN_FRONTEND=noninteractive \
    && apt-get purge -y --auto-remove \
            autoconf \
            automake \
            build-essential \
            cmake \
            g++ \
            gcc \
            libaom-dev \
            libass-dev \
            libdav1d-dev \
            libdrm-dev \
            libfdk-aac-dev \
            libfontconfig1-dev \
            libfreetype6-dev \
            libmp3lame-dev \
            libnuma-dev \
            libopus-dev \
            libssl-dev \
            libsvtav1-dev \
            libtool \
            libv4l-dev \
            libva-dev \
            libvorbis-dev \
            libvpx-dev \
            libx264-dev \
            libx265-dev \
            make \
            meson \
            nasm \
            ninja-build \
            pkg-config \
            python3-dev \
    && \
    echo "**** Refresh all remaining packages ****" \
        && apt-get update \
        && apt-get upgrade -y \
        && apt-get autoremove --purge -y \
        && apt-get clean autoclean -y \
        && rm -rf \
            /var/lib/apt/lists/* \
            /var/tmp/* \
            /tmp/*


# Add local files
COPY /docker/root /

ENTRYPOINT ["/entrypoint.sh"]
CMD ["/usr/bin/unmanic"]

# Unmanic runs on port 8888
EXPOSE 8888/tcp

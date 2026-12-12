ARG BASE_IMAGE=ubuntu:22.04
FROM ${BASE_IMAGE}

ARG LLVM_VERSION=17
ARG IWYU_REF=f25caa280dc3277c4086ec345ad279a2463fea0f
ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update \
    && apt-get install --no-install-recommends --yes \
        ca-certificates \
        cmake \
        curl \
        g++ \
        git \
        make \
    && curl -fsSL https://apt.llvm.org/llvm-snapshot.gpg.key > /etc/apt/trusted.gpg.d/apt.llvm.org.asc \
    && echo "deb http://apt.llvm.org/jammy/ llvm-toolchain-jammy-${LLVM_VERSION} main" > /etc/apt/sources.list.d/llvm.list \
    && apt-get update \
    && apt-get install --no-install-recommends --yes \
        clang-${LLVM_VERSION} \
        libc++-${LLVM_VERSION}-dev \
        libclang-${LLVM_VERSION}-dev \
        llvm-${LLVM_VERSION}-dev \
    && git clone https://github.com/include-what-you-use/include-what-you-use.git /tmp/include-what-you-use \
    && git -C /tmp/include-what-you-use checkout "${IWYU_REF}" \
    && cmake -S /tmp/include-what-you-use -B /tmp/include-what-you-use/build \
        -G "Unix Makefiles" -DCMAKE_PREFIX_PATH="/usr/lib/llvm-${LLVM_VERSION}" \
    && cmake --build /tmp/include-what-you-use/build --parallel "$(nproc)" \
    && cmake --install /tmp/include-what-you-use/build \
    && rm -rf /var/lib/apt/lists/* /tmp/include-what-you-use

FROM eclipse-temurin:25-jdk

ENV TZ=Asia/Tokyo

RUN apt update &&\
    apt install git tree -y --no-install-recommends &&\
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*
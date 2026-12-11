FROM python:3.12-trixie
LABEL maintainer="Felipe Bañados Schwerter <banadoss@ualberta.ca>"

ARG KORP_UID_GID=60005

RUN mkdir /app \
&& groupadd --gid ${KORP_UID_GID} korp \
&& useradd --no-log-init --gid korp --create-home --uid ${KORP_UID_GID} korp \
&& chown korp /app 

WORKDIR /app

# Install corpus workbench
RUN set -eux; \
	apt-get update
RUN apt-get -y upgrade
#RUN apt-get -y install libpcre3-dev
#ADD https://sourceforge.net/projects/cwb/files/cwb/cwb-3.5/source/cwb-3.5.0-src.tar.gz/download cwb_3.5.0-src.tar.gz 
#RUN tar -xvzf cwb_3.5.0-src.tar.gz
#WORKDIR /app/cwb-3.5.0-src
#RUN install-scripts/install-linux
ADD https://www.deb-multimedia.org/pool/main/p/pcre3-dmo/libpcre3-dev_8.39-dmo2_amd64.deb libpcre3-dev_8.39-dmo2_amd64.deb
ADD https://www.deb-multimedia.org/pool/main/p/pcre3-dmo/libpcre3_8.39-dmo2_amd64.deb libpcre3_8.39-dmo2_amd64.deb
ADD https://www.deb-multimedia.org/pool/main/p/pcre3-dmo/libpcre16-3_8.39-dmo2_amd64.deb libpcre16-3_8.39-dmo2_amd64.deb
ADD https://www.deb-multimedia.org/pool/main/p/pcre3-dmo/libpcre32-3_8.39-dmo2_amd64.deb libpcre32-3_8.39-dmo2_amd64.deb
ADD https://www.deb-multimedia.org/pool/main/p/pcre3-dmo/libpcrecpp0v5_8.39-dmo2_amd64.deb libpcrecpp0v5_8.39-dmo2_amd64.deb 

ADD https://sourceforge.net/projects/cwb/files/cwb/cwb-3.5/deb/cwb_3.5.0-1_amd64.deb/download cwb_3.5.0-1_amd64.deb
RUN dpkg -i libpcre3-dev_8.39-dmo2_amd64.deb libpcre3_8.39-dmo2_amd64.deb libpcre16-3_8.39-dmo2_amd64.deb libpcre32-3_8.39-dmo2_amd64.deb libpcrecpp0v5_8.39-dmo2_amd64.deb 
RUN dpkg -i cwb_3.5.0-1_amd64.deb

WORKDIR /app

# Download backend version code
ADD https://github.com/spraakbanken/korp-backend/archive/d69bfe159ad96fde13784149af0d956841249dfc.tar.gz korp_backend.tgz
RUN tar -xvzf korp_backend.tgz \
&& mv korp-backend-d69bfe159ad96fde13784149af0d956841249dfc korp-backend

WORKDIR /app/korp-backend
# Install dependencies, now it includes gunicorn
# Note that the version of gevent required in the maintenance branch is too old for gunicorn
# But the server stops handling requests for any recent gevent starting on 25.8.1.
# So we got the requirements.txt file regenerated using pipenv to the last one that works, 25.5.1.
# This is a problem for later someone, but it seems it will manifest in alternative ways later, 
# but migration away from Flask at spraakbanken/korp-backend might resolve this problem in
# unexpected ways in the future.  Expect to require debugging in the future. This is documentation
# for maintainers of this deployment.

COPY requirements.txt requirements.txt
RUN pip install -r requirements.txt
RUN pip install packaging

COPY config.py instance/config.py
COPY auth.py plugins/json_auth.py

RUN chown -R korp /app \
&& chgrp -R korp /app

WORKDIR /app
COPY import_vrt.sh import_vrt.sh
COPY recount_sentences.sh recount_sentences.sh
COPY update_corpus.sh update_corpus.sh
COPY first_load_corpus.sh first_load_corpus.sh

USER korp
WORKDIR /app
ADD https://api.github.com/repos/UAlbertaALTLab/korp-config/git/refs/heads/main version.json
RUN git clone -b main https://github.com/UAlbertaALTLab/korp-config.git
WORKDIR /app/korp-backend
EXPOSE 1234
ENV CORPUS_REGISTRY="/corpora/registry"

# Start server
CMD CORPUS_REGISTRY="/corpora/registry" gunicorn --worker-class gevent --bind 0.0.0.0:1234 --workers 4 --max-requests 250 --limit-request-line 0 'run:create_app()'

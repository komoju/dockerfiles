ARG RUBY_TAG=latest
ARG PATCHED_JSON_VERSION=2.21.2
FROM public.ecr.aws/docker/library/ruby:${RUBY_TAG}

RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      file \
      git \
      unzip \
      curl \
      autoconf \
      automake \
      default-libmysqlclient-dev \
      default-mysql-client \
      g++ \
      gcc \
      gnupg \
      patch \
      make \
      libbz2-dev \
      libc6-dev \
      liblzma-dev \
      libmagickcore-dev \
      libmagickwand-dev \
      libreadline-dev \
      libtool \
      libxslt-dev \
      libpq-dev \
      libsqlite3-dev \
      libxml2-dev \
      qtbase5-dev qtchooser qt5-qmake qtbase5-dev-tools \
      libqt5webkit5-dev \
      gstreamer1.0-plugins-base \
      gstreamer1.0-tools \
      gstreamer1.0-x \
      imagemagick \
 && apt-get upgrade -y \
 && rm -rf /var/lib/apt/lists/*

# Install Node JS
RUN curl -sL https://deb.nodesource.com/setup_lts.x | bash - \
   && apt-get install -y nodejs \
   && rm -rf /var/lib/apt/lists/*
RUN npm install -g yarn

# Replace Ruby's vulnerable default json gem (CVE-2026-33210, CVE-2026-54696)
# to stay in sync with rails-base. Skips work once Ruby bundles >= 2.19.9.
ARG PATCHED_JSON_VERSION
RUN if ruby -e 'require "json"; exit(Gem::Version.new(JSON::VERSION) < Gem::Version.new("2.19.9"))'; then \
      gem install json -v "${PATCHED_JSON_VERSION}" --no-document --install-dir /tmp/patched-json \
      && ruby -e 'require "fileutils"; \
        FileUtils.rm_rf(Dir[ \
          "#{RbConfig::CONFIG["rubylibdir"]}/json{,.rb}", \
          "#{RbConfig::CONFIG["archdir"]}/json", \
          "#{Gem.default_specifications_dir}/json-*.gemspec", \
          "#{Gem.default_dir}/gems/json-*", \
        ]); \
        %w[gems specifications extensions].each do |dir| \
          src = "/tmp/patched-json/#{dir}"; \
          dst = "#{Gem.default_dir}/#{dir}"; \
          if File.directory?(src); \
            FileUtils.mkdir_p(dst); \
            FileUtils.cp_r("#{src}/.", dst); \
          end; \
        end' \
      && rm -rf /tmp/patched-json; \
    fi \
 && ruby -e 'require "json"; abort "json #{JSON::VERSION} is vulnerable" if Gem::Version.new(JSON::VERSION) < Gem::Version.new("2.19.9")'

ENV LANG C.UTF-8
ENV LC_ALL C.UTF-8

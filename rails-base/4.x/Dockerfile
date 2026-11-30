ARG RUBY_TAG=latest
ARG PATCHED_JSON_VERSION=2.21.2

# Ruby 4.0.x ships a default json gem (2.18.3 in 4.0.10) affected by
# CVE-2026-33210 (fixed in 2.19.2) and CVE-2026-54696 (fixed in 2.19.9).
# Compile a patched 2.x json gem in a throwaway stage so build tools stay out
# of the slim runtime image. Skips work once a future Ruby bundles >= 2.19.9.
FROM public.ecr.aws/docker/library/ruby:${RUBY_TAG} AS json-builder
ARG PATCHED_JSON_VERSION
RUN mkdir -p /opt/patched-json \
 && if ruby -e 'require "json"; exit(Gem::Version.new(JSON::VERSION) < Gem::Version.new("2.19.9"))'; then \
      apt-get update \
      && apt-get install -y --no-install-recommends build-essential \
      && gem install json -v "${PATCHED_JSON_VERSION}" --no-document --install-dir /opt/patched-json \
      && rm -rf /opt/patched-json/cache /opt/patched-json/doc /opt/patched-json/build_info /var/lib/apt/lists/*; \
    fi

FROM public.ecr.aws/docker/library/ruby:${RUBY_TAG}

ENV APP_HOME=/app
ENV PATH=$APP_HOME/bin:$PATH

RUN useradd --user-group --create-home app
RUN mkdir -p $APP_HOME && chown -R app:app $APP_HOME
WORKDIR $APP_HOME

RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      curl \
      file \
      git \
      fonts-ipafont-gothic \
      fonts-unfonts-core \
      imagemagick \
      librsvg2-bin \
      wkhtmltopdf \
      xvfb \
      xauth \
      default-libmysqlclient-dev \
      libxslt1.1 \
      libxml2 \
      libjemalloc2 \
 && apt-get upgrade -y \
 && curl -sL https://deb.nodesource.com/setup_lts.x | bash - \
 && apt-get update \
 && apt-get install -y --no-install-recommends nodejs \
 && rm -rf /var/lib/apt/lists/*

# Setup wkhtmltopdf
RUN echo '#!/bin/bash\nxvfb-run -a --server-args="-screen 0, 1024x768x24" /usr/bin/wkhtmltopdf --enable-local-file-access -q $*' > /usr/bin/wkhtmltopdf.sh && \
    chmod a+x /usr/bin/wkhtmltopdf.sh && \
    ln -s /usr/bin/wkhtmltopdf.sh /usr/local/bin/wkhtmltopdf

# Replace Ruby's vulnerable default json gem with the patched copy built above.
COPY --from=json-builder /opt/patched-json /tmp/patched-json
RUN if [ -d /tmp/patched-json/specifications ]; then \
      ruby -e 'require "fileutils"; \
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
        end'; \
    fi \
 && rm -rf /tmp/patched-json \
 && ruby -e 'require "json"; abort "json #{JSON::VERSION} is vulnerable" if Gem::Version.new(JSON::VERSION) < Gem::Version.new("2.19.9")'

# jemalloc settings
ENV LD_PRELOAD=libjemalloc.so.2
ENV MALLOC_CONF='dirty_decay_ms:1000,narenas:2,background_thread:true'

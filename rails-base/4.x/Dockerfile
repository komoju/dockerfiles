ARG RUBY_TAG=latest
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

# Temporary fix: remove this step once Ruby 4.0 ships json 2.19.2 or newer,
# or NVD lists json 2.18.3 as fixed for CVE-2026-33210.
#
# Replace the default json gem with a release that NVD-based scanners
# recognize as fixed for CVE-2026-33210, using build tools only for this step.
ARG JSON_VERSION=2.19.9
RUN <<'SH'
set -eu
savedAptMark="$(apt-mark showmanual)"
apt-get update
apt-get install -y --no-install-recommends gcc libc6-dev make
gem install json --version "$JSON_VERSION" --no-document
ruby - <<'RUBY'
require "fileutils"
require "rubygems/uninstaller"

version = ENV.fetch("JSON_VERSION")
spec = Gem::Specification.find_by_name("json", version)
spec_source = spec.to_ruby
old_default_specs = Gem::Specification.default_stubs.select { |stub| stub.name == "json" }
rubylibdir = RbConfig::CONFIG.fetch("rubylibdir")
archdir = RbConfig::CONFIG.fetch("archdir")

FileUtils.rm_rf([File.join(rubylibdir, "json.rb"), File.join(rubylibdir, "json"), File.join(archdir, "json")])

{ File.join(spec.full_gem_path, "lib") => [rubylibdir, "**/*.rb"],
  spec.extension_dir => [archdir, "**/*.#{RbConfig::CONFIG.fetch("DLEXT")}"] }.each do |source, (destination, pattern)|
  Dir.glob(pattern, base: source).each do |path|
    FileUtils.mkdir_p(File.dirname(File.join(destination, path)))
    FileUtils.cp(File.join(source, path), File.join(destination, path))
  end
end

Gem::Uninstaller.new("json", version: version, executables: true, force: true).uninstall
old_default_specs.each { |stub| File.delete(stub.loaded_from) }
File.write(File.join(Gem.default_specifications_dir, "#{spec.full_name}.gemspec"), spec_source)
RUBY
rm -rf "$HOME/.cache/gem"
apt-mark auto '.*' > /dev/null
apt-mark manual $savedAptMark > /dev/null
apt-get purge -y --auto-remove
rm -rf /var/lib/apt/lists/*
SH
# End of temporary fix for CVE-2026-33210.

# Setup wkhtmltopdf
RUN echo '#!/bin/bash\nxvfb-run -a --server-args="-screen 0, 1024x768x24" /usr/bin/wkhtmltopdf --enable-local-file-access -q $*' > /usr/bin/wkhtmltopdf.sh && \
    chmod a+x /usr/bin/wkhtmltopdf.sh && \
    ln -s /usr/bin/wkhtmltopdf.sh /usr/local/bin/wkhtmltopdf

# jemalloc settings
ENV LD_PRELOAD=libjemalloc.so.2
ENV MALLOC_CONF='dirty_decay_ms:1000,narenas:2,background_thread:true'

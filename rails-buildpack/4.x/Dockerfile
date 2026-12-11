ARG RUBY_TAG=latest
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

# Temporary fix: remove this step once Ruby 4.0 ships json 2.19.2 or newer,
# or NVD lists json 2.18.3 as fixed for CVE-2026-33210.
#
# Replace the default json gem with a release that NVD-based scanners
# recognize as fixed for CVE-2026-33210.
ARG JSON_VERSION=2.19.9
RUN <<'SH'
set -eu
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
SH
# End of temporary fix for CVE-2026-33210.

ENV LANG C.UTF-8
ENV LC_ALL C.UTF-8

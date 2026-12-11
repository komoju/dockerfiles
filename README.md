Dockerfiles
-----------

This repository is used to automate building and stashing specific versions of dependencies that our applications rely on. This prevents sudden changes such as

- changes of the base image from bookworm to buster
- supply chain vulnerabilities

that create unexpected breakages in our applications.

# rails-base

rails-base contains common dependencies that our applications use. You can use `public.ecr.aws/degica/rails-base:<version>` to build your rails application.

# rails-buildpack

rails-buildpack image includes common dependencies required to build a rails application.
You can use `rails-buildpack` for your CI or builder of a multi-stage build.

# Multi-stage example build

```
FROM degica/rails-buildpack:4.0.10 AS builder

COPY Gemfile $APP_HOME/
COPY Gemfile.lock $APP_HOME/
RUN bundle install --without development test

ADD package.json $APP_HOME/
ADD yarn.lock $APP_HOME/
RUN yarn

ADD . $APP_HOME

RUN bundle exec rake assets:precompile RAILS_ENV=production


FROM degica/rails-base:4.0.10

ENV APP_HOME=/app

RUN useradd --user-group app
RUN mkdir -p $APP_HOME && chown -R app:app $APP_HOME
WORKDIR $APP_HOME

COPY --from=builder /usr/local/bundle /usr/local/bundle
ADD --chown=app:app . $APP_HOME
COPY --from=builder --chown=app:app public/assets public/assets

USER app
```

Add to gitlab.yml (usual at /var/opt/gitlab/gitlab-rails):
To section "omniauth":

Change:

    enabled: false

to:

    enabled: true

Then add:

    providers:
      - { name: 'syncrocity_oauth2', app_id: 'app_id',
          app_secret: 'app_secret',
          args: ['http://oauth.server.host.name', 'mail.domain'] }

And use this if you want:

    # create account at first login
    allow_single_sign_on: true

    # don't want to approve new accounts with administrator
    block_auto_created_users: false

    # try to use oauth2 without login screen
    auto_sign_in_with_provider: 'syncrocity_oauth2'

Add to gitlab's Gemfile (in /opt/gitlab/embedded/service/gitlab-rails):
    
    gem "omniauth-syncrocity-oauth2", github: 'miptliot/omniauth-syncrocity-oauth2'

Don't forget to run:

    /opt/gitlab/embedded/bin/chpst -e /opt/gitlab/etc/gitlab-rails/env /opt/gitlab/embedded/bin/bundle install

Callback url: http://gitlab_host.name/users/auth/syncrocity_oauth2/callback
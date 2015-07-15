Add to gitlab.yml (usual at /var/opt/gitlab/gitlab-rails):
To section "omniauth":

    providers:
      - { name: 'syncrocity_oauth2', app_id: '2c59e4c9bc6340312833429aa4c1eedc38f0a4e17bfb7deb04c74ed4eb1fef75',
          app_secret: '4d1c8017463900f9fa3121a09180d088596797ad5f9c5e369882132c495dac1f',
          args: ['http://localhost:5000’, ‘mail_domain.com'] }

And use this if you want:

    # create account at first login
    allow_single_sign_on: true

    # don't want to approve new accounts with administrator
    block_auto_created_users: false

Add to gitlab's Gemfile (in /opt/gitlab/embedded/service/gitlab-rails):
    
    gem "omniauth-syncrocity-oauth2", github: 'miptliot/omniauth-syncrocity-oauth2'

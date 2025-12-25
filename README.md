# [Ghost 6.X](https://github.com/TryGhost/Ghost) on [Heroku](https://heroku.com)

Deploy the latest Ghost v6 blogging platform on Heroku with one click.

Ghost is the world's most popular modern publishing platform for creating a new media platform. It has been used by Apple, SkyNews, Buffer, OpenAI, and thousands more.

You can visit the project's website at [https://ghost.org](https://ghost.org), or read the docs on [https://ghost.org/docs](https://ghost.org/docs).

## Deploy

[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/knabe/ghost-v6-on-heroku)

If the above button does not work for you, disable anything that might be blocking Heroku from inferring the referrer (e.g. Brave shield), or try this direct link: https://heroku.com/deploy?template=https://github.com/knabe/ghost-v6-on-heroku

**NOTE**: We do _not_ support deploying by downloading the source file or by copying over a cloned folder. Downloading/copying folders tends to break symlinks, so we recommend that you deploy by clicking the button in this repository or your fork on GitHub.

## Things You Should Know

After deployment:

- First, visit Ghost at `https://YOURAPPNAME.herokuapp.com/ghost` to set up your admin account.
- The app may take a few minutes to come to life.
- Your blog will be publicly accessible at `https://YOURAPPNAME.herokuapp.com`.
- If you subsequently set up a [custom domain](https://devcenter.heroku.com/articles/custom-domains) for your blog, you'll need to update your Ghost blog's `APP_PUBLIC_URL` environment variable accordingly.
- If you create a lot of content or decide to scale-up the dynos to support more traffic, a more substantial, paid database plan will be required.

## Requirements

- **Node.js**: 20.x (set automatically via `engines` in package.json)
- **Database**: JawsDB MySQL add-on (automatically provisioned)
- **Mail**: Mailgun add-on (automatically provisioned)

## Enable SSL using Cloudflare

Please checkout [this article](https://support.cloudflare.com/hc/en-us/articles/205893698-Configure-Cloudflare-and-Heroku-over-HTTPS).

## Configuring S3 File Uploads

The blog supports S3 file storage for persistent image uploads (Heroku's filesystem is ephemeral). To configure S3:

1. Create an S3 bucket on Amazon AWS
2. Set the following environment variables on your Heroku app:

| Variable | Description |
|----------|-------------|
| `S3_ACCESS_KEY_ID` | AWS access key with S3 permissions |
| `S3_ACCESS_SECRET_KEY` | AWS secret key |
| `S3_BUCKET_NAME` | Name of your S3 bucket |
| `S3_BUCKET_REGION` | Region slug (e.g. `us-east-1`, `eu-west-1`) |
| `S3_ASSET_HOST_URL` | Optional. Custom domain or path-style URL with trailing slash |

See [AWS S3 regions](http://docs.aws.amazon.com/general/latest/gr/rande.html#s3_region) for a full list.

## Setting Up SMTP Service

When you spin up your Heroku dyno for the first time, Mailgun is set up with a sandbox account by default. This means sending emails to only authorized recipients is supported.

To send emails to any address, you'll need to:
1. Add a custom domain in Mailgun
2. Verify your domain via Mailgun

Access the Mailgun dashboard via: Heroku Dashboard > Your App > Resources > Mailgun add-on

See [Mailgun Authorized Recipients](https://help.mailgun.com/hc/en-us/articles/217531258-Authorized-Recipients) for more details.

## Changing Config Variables

You can update environment variables like `APP_PUBLIC_URL`, `MAILGUN_API_KEY`, `S3_ACCESS_KEY_ID`, etc. using the Heroku CLI or Dashboard:

```bash
# Example: Update the public URL
heroku config:set APP_PUBLIC_URL="https://yourdomain.com" -a your-app-name
```

## Troubleshooting

### Database Migrations
If you see version mismatch errors after an update, run:
```bash
heroku run "cd ghost && NODE_ENV=production npx knex-migrator migrate" -a your-app-name
heroku restart -a your-app-name
```

### Theme Missing
The Casper and Lyra themes are installed by default. If you see a missing theme error, check that `/content/themes/` contains the theme files.

### Build Cache Issues
If you encounter stale build issues:
```bash
heroku builds:cache:purge -a your-app-name --confirm your-app-name
git commit --allow-empty -m "Rebuild"
git push heroku main
```

## Problems or Need Help?

- [Open an Issue](https://github.com/knabe/ghost-v6-on-heroku/issues/new)
- [Use GitHub Discussions](https://github.com/knabe/ghost-v6-on-heroku/discussions)

## Credits

Based on the original [ghost-v5-on-heroku](https://github.com/thelovekesh/ghost-v5-on-heroku) by thelovekesh.

## License

Released under the [MIT license](./LICENSE), just like the Ghost project itself.

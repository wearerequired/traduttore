---
layout: default
title: Bitbucket Repository Configuration
nav_order: 5
---

#  Bitbucket Repository Configuration

Traduttore supports both private and public Git repositories hosted on [Bitbucket.org](https:/bitbucket.org).

Mercurial repositores are not supported at this time. If you want to use Traduttore with Mercurial repositories, please [open an issue in our bug tracker](https://github.com/wearerequired/traduttore/issues).

## Repository Access

Traduttore connects to Bitbucket via either HTTPS or SSH to fetch a project's repository. If your projects are not public, you need to make sure that the server has access to them by providing an SSH key. You can do this by adding an [access key](https://confluence.atlassian.com/bitbucket/access-keys-294486051.html) in your repository settings.

## Webhooks

To enable automatic string extraction from your Bitbucket projects, you need to create a new webhook for each of them.

1. In your repository, go to Settings -> Webhooks. You might need to enter your password.
2. Click on "Add webhook".
3. Enter a descriptive title and set `https://<url-to-your-glotpress-site>.com/wp-json/traduttore/v1/incoming-webhook` as the URL.
4. Enter and remember a secret.
5. Make sure the `Status` is "Active"
6. Keep "Repository push" as the trigger.

Now, every time you push changes to Bitbucket, Traduttore will get notified and then attempts to update the project's translatable strings automatically.

**Note:** The `TRADUTTORE_BITBUCKET_SYNC_SECRET` constant needs to be defined in your `wp-config.php` file to enable webhooks. Use the secret from step 4 for this.

Check out the [Configuration](configuration.md) section for a list of possible constants.

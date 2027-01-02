---
title: Automatio
tags:
  - file-management
docId: G7HyoSVn8efFFAYK
metadata:
  title: Working with Files in Storj with an Automatio Agent
  description:
    How to give an Automatio agent access to one Storj bucket with S3 credentials,
    so that it can upload, list, read and delete files there.
---

[Automatio](https://automatio.ai) is a hosted AI agent for automation, coding and research that you work with in a chat. With S3 credentials for one of your buckets, the agent can save its results in Storj, list the files in the bucket, read them and delete the ones you name.

The agent works from a project, which is a small Linux computer of its own. It uses a standard S3 client there, such as `boto3`, through the Storj S3-compatible gateway. Automatio has no built-in Storj connector, and this is not a backup or sync service.

## Before you begin

- [Create a Storj account](docId:HeEf9wiMdlQx9ZdS_-oZS) and [create a bucket](docId:pxdnqsVDjCLZgeEXt2S6x).
- Create an [Automatio account](https://automatio.ai). It is free to start, and the agent's work uses credits.

## Create S3 credentials for one bucket

Follow [](docId:_xWsamBjOsZYyu9xtQCm5#create-s3-credentials) with these choices:

1. Choose **S3 Credentials** as the access type, then **Advanced**.
2. Allow **Read**, **Write**, **List** and **Delete**. Leave out **Write** and **Delete** if the agent should only read. Object lock and bucket notification permissions are not needed.

   ![The Access Permissions step in the Storj console with Read, Write, List and Delete selected](https://link.us1.storjshare.io/raw/jua7rls6hkx5556qfcmhrqed2tfa/docs/images/automatio/automatio-storj-1-permissions.png)

3. Choose **Select Buckets** and pick the one bucket the agent should use.

   ![The Bucket Restrictions step in the Storj console with one bucket selected](https://link.us1.storjshare.io/raw/jua7rls6hkx5556qfcmhrqed2tfa/docs/images/automatio/automatio-storj-2-select-bucket.png)

4. Set an expiration date if you need the access only for a while.

Copy the **Access Key** and the **Secret Key**. They are shown only once.

## Save the credentials in Automatio

1. In Automatio, open **Integrations** and then the **API Keys** tab.
2. Click **Add API Key**, name it `STORJ_ACCESS_KEY` and paste the access key.
3. Click **Add API Key** again, name it `STORJ_SECRET_KEY` and paste the secret key.

Don't paste the keys into the chat, because everything in a chat is saved.

## Run a first task

1. Start a new chat and send this message with the name of your bucket:

   ```text
   Make a small text file named hello.txt with three lines, upload it to my Storj bucket
   <BUCKET_NAME> (S3 endpoint https://gateway.storjshare.io), list the bucket, then read
   the file back and show me its text. My keys are saved as STORJ_ACCESS_KEY and
   STORJ_SECRET_KEY.
   ```

2. The agent creates a project and asks for the two keys. In the project panel, open **Project** and then **Environment variables**.
3. Select `STORJ_ACCESS_KEY` and `STORJ_SECRET_KEY`, click **Save**, then **Restart now**.

   ![The Environment variables tab of an Automatio project with the two Storj keys selected and the other saved keys covered](https://link.us1.storjshare.io/raw/jua7rls6hkx5556qfcmhrqed2tfa/docs/images/automatio/automatio-storj-3-environment-variables.png)

4. Write `go on` in the chat. The agent uploads the file, lists the bucket and shows the text it read back.

   ![The agent's answer in Automatio: the file was uploaded, listed in the bucket and read back](https://link.us1.storjshare.io/raw/jua7rls6hkx5556qfcmhrqed2tfa/docs/images/automatio/automatio-storj-4-result.png)

Open the bucket in the Storj console to see the file. For the next task with this bucket, stay in the same chat.

{% callout type="warning"  %}
Everyone you invite to the project can read the keys inside it, so use credentials for one bucket only. When you ask the agent to delete a file, it does so without a separate confirmation. For files you must not lose, create credentials without **Write** and **Delete**.
{% /callout %}

## If an upload fails

Newer `boto3` versions send checksums in a way the gateway refuses with `MissingContentLength`. In our test the agent corrected this by itself. If it does not, ask it to set `request_checksum_calculation="when_required"` in the client's configuration, or to install `boto3` 1.35.99. See [](docId:eZ4caegh9queuQuaazoo).

## Remove the access

Delete the access in **Access Keys** in the Storj console. The gateway then refuses the keys. Delete the two saved keys in Automatio as well. Your files stay in the bucket.

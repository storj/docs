---
title: OLake
tags:
  - cloud-ops
docId: 58NL3BaejkcIIHfc
metadata:
  title: Writing Database Tables to Storj as Parquet with OLake
  description:
    How to write Parquet files from a database to a Storj bucket with OLake Go,
    through the Storj S3-compatible gateway.
---

[OLake Go](https://olake.io/docs/) is an open-source EL (Extract-Load) platform that writes Apache Iceberg tables or Parquet files to object storage. It supports Incremental Sync, Change Data Capture (CDC), and stateful, resumable syncs.

This guide writes Parquet files from a database to a Storj bucket through the Storj S3-compatible gateway.

## Before you begin

- [Create a Storj account](https://storj.io/signup).
- [Create a bucket](docId:pxdnqsVDjCLZgeEXt2S6x).
- [Create S3 credentials](docId:_xWsamBjOsZYyu9xtQCm5#create-s3-credentials): choose **S3 Credentials** as the access type, and copy the **Access Key** and **Secret Key**.
- Install Docker.
- Make a config folder with a `source.json` for your database. For Postgres, see the [OLake Go Postgres source](https://olake.io/docs/connectors/postgres/).

## Configure the destination

In the config folder, create `destination.json`:

```json
{
  "type": "PARQUET",
  "writer": {
    "s3_bucket": "<BUCKET_NAME>",
    "s3_region": "global",
    "s3_access_key": "<ACCESS_KEY>",
    "s3_secret_key": "<SECRET_KEY>",
    "s3_endpoint": "https://gateway.storjshare.io",
    "s3_path": "/olake"
  }
}
```

`s3_endpoint` sends the writes to the Storj gateway. Put the bucket name without `s3://`.

Check the destination. Replace `[SOURCE-TYPE]` with your source, for example `postgres`:

```bash
docker run --pull=always \
-v "[PATH_OF_CONFIG_FOLDER]:/mnt/config" \
olakego/source-[SOURCE-TYPE]:latest \
check \
--destination /mnt/config/destination.json
```

A passing check prints a `connectionStatus` line with `"status":"SUCCEEDED"`. OLake Go creates a test folder named `olake_writer_test` with a single text file in it.

## Run a sync

Discover the tables in your source:

```bash
docker run --pull=always \
-v "[PATH_OF_CONFIG_FOLDER]:/mnt/config" \
olakego/source-[SOURCE-TYPE]:latest \
discover \
--config /mnt/config/source.json
```

Start the first sync:

```bash
docker run --pull=always \
-v "[PATH_OF_CONFIG_FOLDER]:/mnt/config" \
olakego/source-[SOURCE-TYPE]:latest \
sync \
--config /mnt/config/source.json \
--selected-streams /mnt/config/selected_streams.json \
--available-streams /mnt/config/available_streams.json \
--destination /mnt/config/destination.json
```

The first sync writes `state.json` to the config folder. For later CDC or incremental syncs, add `--state /mnt/config/state.json` to the same command.

## Check the files

List the files in the bucket:

```bash
aws s3 ls --recursive s3://<BUCKET_NAME>/olake/ --endpoint-url https://gateway.storjshare.io
```

Each table gets a folder, for example `olake/postgres_shop_public/orders/`, with `.parquet` files in it.

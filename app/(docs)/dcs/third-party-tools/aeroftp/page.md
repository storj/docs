---
title: AeroFTP
tags:
  - file-management
docId: 8gJ53glzZu6E3pi4
metadata:
  title: Managing files in Storj with AeroFTP
  description: Connect AeroFTP to a Storj bucket using the Storj preset and S3 credentials, then upload, download, and sync files.
---

[AeroFTP](https://aeroftp.app) is a free, [open-source file manager](https://github.com/axpdev-lab/aeroftp) (GPL-3.0 or later) for Linux, Windows, and macOS. It includes a Storj preset and a command-line interface.

## Before you start

1. [Create a Storj account](docId:HeEf9wiMdlQx9ZdS_-oZS) and [create a bucket](docId:pxdnqsVDjCLZgeEXt2S6x).
2. [Create S3 credentials](docId:_xWsamBjOsZYyu9xtQCm5#create-s3-credentials) for the bucket. Keep the access key, secret key, and endpoint handy.
3. [Download AeroFTP](https://github.com/axpdev-lab/aeroftp/releases) and install it for your operating system.

## Connect to Storj

1. Open AeroFTP and select **Add Service**. Under **S3 / Object Storage**, search for **Storj** and select it.
![](https://link.us1.storjshare.io/raw/jua7rls6hkx5556qfcmhrqed2tfa/docs/images/AeroFTP/aeroftp-storj-1-add-service.png)
2. In **Quick Connect**, paste your access key into **Access Key ID** and your secret key into **Secret Access Key**.
3. Under **Satellite Gateway**, select the gateway that matches your S3 endpoint. For example, choose **US1: North America** for `https://gateway.storjshare.io`.
4. Enter your **Bucket Name** and give the connection a **Profile name**.
![](https://link.us1.storjshare.io/raw/jua7rls6hkx5556qfcmhrqed2tfa/docs/images/AeroFTP/aeroftp-storj-2-quick-connect.png)
5. Click **Save**, then connect to the saved profile from **My Servers**.

## Transfer and sync files

- To upload, drag files from the local panel to the bucket in the remote panel.
- To download, drag files from the remote panel to a local folder.
- To sync, open the two folders in the local and remote panels. Open **AeroSync** and compare the folders in **Compare**. In **Plan**, choose a preset and review the changes, including any deletions, before clicking **Execute**.

For more details, see the [AeroFTP guide to Storj](https://docs.aeroftp.app/providers/storj).

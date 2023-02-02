## Host a personal website for a few bucks per month

This repository demonstrates who to host a website
built with Ruby Jekyll and Tailwind CSS
that is deployed to Amazon S3 with Cloudfront
and deployed via GitHub Actions.

##### Overview

* Create a Jekyll site using Tailwind. (clone this repository)
* Create an Amazon S3 Bucket.
* Create an Amazon IAM Account.
* Create an Amazon Cloudfront distribution.
* Create an SSL/TLS certificate using Amazon ACM (Amazon Certificate Manager)
* Buy a new website domain, or use an existing domain.

##### Steps involved

* clone or fork this repository to your own GitHub repo
* set the variables defined in `/.github/workflows/build-and-deploy.yml`
  * AWS_ACCESS_KEY
  * AWS_SECRET_ACCESS_KEY
  * AWS_SECRET_ACCESS_KEY
  * AWS_DEFAULT_REGION
  * AWS_CLOUDFRONT_DISTRIBUTION_ID
  * JEKYLL_PAT

##### Instructions

* Create an Amazon IAM Account.
* Create an Amazon S3 Bucket.
  * Set the permissions on the bucket; reference the IAM Account and the Cloudfront Distribution
* Create an SSL/TLS certificate using Amazon ACM (Amazon Certificate Manager)
* Create an Amazon Cloudfront distribution.
  * Point Cloudfront at the S3 bucket
  * Specify the Certificate created with ACM, for use with the Cloudfront distribution.
* For the website domain, set a CNAME to the public Cloudfront URL.
  * Set CNAME to verify the domain for use with the Certificate created with ACM.
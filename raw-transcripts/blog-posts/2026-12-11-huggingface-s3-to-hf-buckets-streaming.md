# Petabyte-scale streaming copy from Amazon S3 to Hugging Face Buckets
# URL: https://huggingface.co/blog/hf-s3ream
# Date: 2026-12-11
# Source: Hugging Face Blog
# Author: Mathieu Morlon (glutamatt)

Tool: hf-s3ream (Apache-2.0 open source). Copies data from S3 into a Hugging Face Storage Bucket using HF Jobs — cloud-to-cloud, no need to pipe through the user's machine.

## Usage

- **CLI:** Install `hf` CLI extension, run `hf s3ream` with source/destination paths
- **Browser:** HF Space web interface with live progress graph and cost display

Copies continue if terminal/browser closes; can be reattached, stopped, or checked later.

## Architecture

- Planner job lists source, splits into ranges, starts one copier job per range
- Copiers read from S3 and write to bucket using Xet (uploads only new chunks)
- Planner adjusts copier count based on measured throughput; verifies file counts at end
- `--skip-existing` for interrupted/repeated copies

## Results

- Petabyte-scale test: ~1,017 TiB, 11.7M files, in 5h 40m
- ~50 GiB/s average throughput
- Under $1 of Jobs cost per TiB
- ~1.1 GiB/s per copier; ~1,000 files/second per bucket limit for small files

## Limits

- Not ideal for small copies (use `hf sync` or rclone)
- Doesn't copy S3 versions, metadata, or tags; never deletes destination files
- Requester Pays and VPC-restricted buckets unsupported

## Real-World Usage

Common Crawl uses hf-s3ream for monthly crawl copies into a public bucket.

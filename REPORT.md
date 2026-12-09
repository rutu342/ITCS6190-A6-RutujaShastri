# Assignment #6: Report

**Name:** Rutuja Hemant Shastri
**Student ID:** 801484366
**Email:** rshastri@charlotte.edu

---

## Seed and day

Seed used for `datagen.py`: 801484366

Your day for query 3: 2026-09-17

Account used (own account on the free plan, or Learner Lab): Own account on the free plan (region us-east-2, Ohio)

---

## The Glue job

The two lines printed by the job on Glue (Run details, Cloudwatch logs, Output logs):

```
trips written: 60000   zone_daily rows: 750
total revenue: 1101370.83
```

![Glue run](screenshots/1_glue_run.png)
![S3 partitions](screenshots/2_s3_partitions.png)

Duration of the run, number of workers, and your estimate of what the run cost (Glue bills
per DPU-hour; a G.1X worker is 1 DPU; look up the current price for `us-east-1`):

The run took 1 min 11 s (71 seconds) on 2 G.1X workers = 2 DPU. Glue bills about $0.44 per
DPU-hour, per second, with a 1-minute minimum. Cost = 2 DPU x (71/3600 h) x $0.44 = about
$0.017 (under 2 cents).

In the hands-ons you started a Spark cluster with Docker before every job. What did you
have to start or manage here, and what did Glue do for you? Name one thing you give up in
exchange.

I did not start or manage any cluster. I only chose the script, the IAM role, the number and
type of workers, and the input/output parameters. Glue provisioned the Spark workers, ran the
job, sent the logs to CloudWatch and shut everything down when it finished, so I paid only for
the 71 seconds of execution. In exchange I give up control: I cannot choose the machine, the
Spark setup or the configuration as freely as on my own cluster, and each run has a startup delay.

## Catalog and Athena

![Tables](screenshots/3_tables.png)
![Query 3](screenshots/4_athena_q3.png)

Size of `raw/` and size of `processed/` in S3 (Calculate total size):

`raw/` (CSV): about 3.4 MB. `processed/` (Parquet): about 1.8 MB.

The result of each query is in `results/`. One sentence on what each result tells you, and
its Data scanned:

- Query 1: It shows which five pickup zones earned the most revenue in September, together with their borough and number of trips, so these are the busiest, most valuable areas , Data scanned: 6.27 KB.
- Query 2: It compares trips, total revenue and average fare for each payment type, showing which payment methods are used most and which bring in the most money. Data scanned: 286.48 KB.
- Query 3:It shows, for 2026-09-17, the single busiest pickup hour in each borough, so it tells when demand peaks in each part of the city on that day. Data scanned: 2.24 KB.

The experiment: Data scanned by the sum of fares over all trips, and by the same sum for
your day only. Explain the difference: what did the job do that makes it possible, and how
does Athena use it?

The sum over all trips scanned 269.25 KB. The same sum for 2026-09-17 only scanned 9.09 KB,
about 30 times less. The Spark job wrote `trips/` partitioned by `pickup_date`, one folder
per day (30 folders), and the crawler registered `pickup_date` as a partition key. When a query
filters on `pickup_date`, Athena applies partition pruning: it reads only the folder
`pickup_date=2026-09-17` and skips the other 29, so it scans and pays for far less data.

Athena bills by data scanned. Give two reasons why these queries would cost more on the
original CSV file than on your Parquet tables.

1. CSV is row-based, uncompressed text, so Athena must read every column of every row even
   for a query that needs a single column such as `fare`. Parquet is columnar and compressed,
   so Athena reads only the needed columns and fewer bytes (3.4 MB of CSV vs 1.8 MB of Parquet).
2. A single CSV file has no partitions (and no column statistics), so a filter on one day
   cannot skip data and Athena scans the whole file every time.

## Security

The role used `AmazonS3FullAccess`. Write the IAM policy (JSON) that would give the job only
what it needs: read `raw/`, write `processed/`, in your bucket only.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListOnlyThisBucket",
      "Effect": "Allow",
      "Action": ["s3:ListBucket", "s3:ListBucketMultipartUploads"],
      "Resource": "arn:aws:s3:::ridecity-801484366"
    },
    {
      "Sid": "ReadRaw",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::ridecity-801484366/raw/*"
    },
    {
      "Sid": "WriteProcessed",
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject",
        "s3:DeleteObject",
        "s3:AbortMultipartUpload",
        "s3:ListMultipartUploadParts"
      ],
      "Resource": "arn:aws:s3:::ridecity-801484366/processed/*"
    }
  ]
}
```

(`AWSGlueServiceRole` stays attached; Glue also needs access to its own
`aws-glue-assets-...` bucket for the script and temporary files.)

## Cleanup

![Cleanup](screenshots/5_cleanup.png)

What you deleted, in order:

1. Glue job `ridecity-a6`
2. Crawler `ridecity-crawler`
3. Database `ridecity_db` (with its tables `trips` and `zone_daily`)
4. S3 bucket `ridecity-801484366` (emptied first)
5. S3 bucket `aws-glue-assets-050198504290-us-east-2` (emptied first)
6. IAM role `ridecity-glue-role`

## Problems

The first run of the job failed with `PATH_NOT_FOUND: Path does not exist:
s3://ridecity-801484366/raw/trips_history.csv`. I checked the bucket (the files were in
`raw/`) and the role's permissions, and ran the job again. The second run succeeded. No other
errors.

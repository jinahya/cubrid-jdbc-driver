# Deploying to the Central

The history of deploying the drivers to the [Maven Central Repository](https://central.sonatype.com/artifact/io.github.jinahya/cubrid-jdbc-driver).

## Rules

* **Never deploy every version at once.** The Central has throttled this account for a massive upload before. Deploy one batch at a time, and leave time between batches.
* Each version uploads about 1.1 MB (jar, `-sources.jar`, `-javadoc.jar`, pom; plus signatures and checksums), so a batch of 10 is about 11 MB. All 145 versions are about 158 MB.
* A release on the Central cannot be removed. Before each batch, make sure none of its versions has appeared as [`org.cubrid:cubrid-jdbc`](https://central.sonatype.com/artifact/org.cubrid/cubrid-jdbc); if one has, drop that module instead of deploying it.
* Record every attempt in the [log](#log), including failures, right after it happens.

## Deploying a batch

```shell
# the versions of the batch, from the plan below
versions="11.3.1.0050 11.3.0.0047 ..."
mvn -P central-releases clean deploy -pl "$(echo $versions | tr ' ' '\n' | sed 's|^|drivers/|' | paste -sd, -)"
```

Then:

1. Note the deployment ID that `central-publishing-maven-plugin` prints.
2. Check the deployment on <https://central.sonatype.com/publishing/deployments>, and publish it there if it is not published automatically.
3. Once the versions show up on <https://repo1.maven.org/maven2/io/github/jinahya/cubrid-jdbc-driver/>, mark the batch as deployed in the plan, and add a row to the log.

## Plan

Newest first, 10 versions per batch. Fill in *Deployed* (date) when a batch is published.

| Batch | # | Versions | Deployed |
|---|---|---|---|
| 1 | 10 | `11.3.1.0050`, `11.3.0.0047`, `11.2.1.0040`, `11.2.1.0038`, `11.2.0.0035`, `11.1.1.0030`, `11.1.1.0028`, `11.1.0.0027`, `11.0.17.0452`, `11.0.16.0419` | |
| 2 | 10 | `11.0.15.0402`, `11.0.14.0388`, `11.0.13.0378`, `11.0.12.0375`, `11.0.11.0365`, `11.0.10.0341`, `11.0.9.0331`, `11.0.8.0319`, `11.0.7.0317`, `11.0.6.0313` | |
| 3 | 10 | `11.0.5.0299`, `11.0.4.0297`, `11.0.3.0293`, `11.0.2.0291`, `11.0.1.0286`, `11.0.0.0248`, `10.2.19.9052`, `10.2.18.9024`, `10.2.17.9008`, `10.2.16.8997` | |
| 4 | 10 | `10.2.15.8978`, `10.2.14.8955`, `10.2.13.8952`, `10.2.12.8947`, `10.2.11.8944`, `10.2.10.8925`, `10.2.8.8904`, `10.2.7.8896`, `10.2.6.8891`, `10.2.5.8886` | |
| 5 | 10 | `10.2.4.8884`, `10.2.3.8881`, `10.2.2.8874`, `10.2.1.8849`, `10.2.0.8797`, `10.1.8.7823`, `10.1.7.7819`, `10.1.6.7817`, `10.1.5.7809`, `10.1.4.7800` | |
| 6 | 10 | `10.1.3.7765`, `10.1.2.7694`, `10.1.1.7691`, `10.1.0.7663`, `10.0.0.1376`, `9.3.9.0002`, `9.3.8.0003`, `9.3.7.0008`, `9.3.6.0002`, `9.3.5.0002` | `9.3.5.0002`, `9.3.6.0002`, `9.3.7.0008`: 2026-12-29 |
| 7 | 10 | `9.3.4.0002`, `9.3.3.0014`, `9.3.2.0016`, `9.3.1.0005`, `9.3.0.0206`, `9.2.30.0004`, `9.2.29.0001`, `9.2.28.0004`, `9.2.27.0010`, `9.2.26.0004` | `9.2.26.0004`, `9.2.27.0010`, `9.2.28.0004`: 2026-12-27; the rest: 2026-12-29 |
| 8 | 10 | `9.2.25.0003`, `9.2.24.0002`, `9.2.23.0002`, `9.2.22.0003`, `9.2.21.0005`, `9.2.20.0003`, `9.2.19.0003`, `9.2.18.0004`, `9.2.17.0002`, `9.2.16.0003` | `9.2.16.0003`, `9.2.17.0002`, `9.2.18.0004`: 2026-12-26; the rest: 2026-12-27 |
| 9 | 10 | `9.2.15.0002`, `9.2.14.0004`, `9.2.13.0003`, `9.2.12.0006`, `9.2.11.0005`, `9.2.10.0001`, `9.2.9.0002`, `9.2.6.0002`, `9.2.5.0001`, `9.2.3.0005` | `9.2.3.0005`, `9.2.5.0001`, `9.2.6.0002`: 2026-12-20; the rest: 2026-12-26 |
| 10 | 10 | `9.2.1.0020`, `9.2.0.0155`, `9.1.0.0212`, `9.0.0.0478`, `8.4.4.19002`, `8.4.4.18002`, `8.4.4.17007`, `8.4.4.16002`, `8.4.4.15002`, `8.4.4.14008` | `8.4.4.14008`, `8.4.4.15002`, `8.4.4.16002`: 2026-12-17; the rest: 2026-12-20 |
| 11 | 10 | `8.4.4.13002`, `8.4.4.12003`, `8.4.4.11004`, `8.4.4.10001`, `8.4.4.9008`, `8.4.4.8004`, `8.4.4.7004`, `8.4.4.6001`, `8.4.4.5002`, `8.4.4.4007` | `8.4.4.4007`, `8.4.4.5002`, `8.4.4.6001`: 2026-12-16; the rest: 2026-12-17 |
| 12 | 10 | `8.4.4.3003`, `8.4.4.1001`, `8.4.4.0227`, `8.4.3.11001`, `8.4.3.10001`, `8.4.3.9001`, `8.4.3.8002`, `8.4.3.7001`, `8.4.3.6001`, `8.4.3.5001` | `8.4.3.5001`, `8.4.3.6001`, `8.4.3.7001`: 2026-12-15; the rest: 2026-12-16 |
| 13 | 10 | `8.4.3.4002`, `8.4.3.3001`, `8.4.3.1005`, `8.4.3.0150`, `8.4.1.35003`, `8.4.1.34002`, `8.4.1.33006`, `8.4.1.32003`, `8.4.1.31007`, `8.4.1.30011` | `8.4.1.30011`, `8.4.1.31007`, `8.4.1.32003`: 2026-12-12; the rest: 2026-12-15 |
| 14 | 10 | `8.4.1.29001`, `8.4.1.28003`, `8.4.1.25004`, `8.4.1.24002`, `8.4.1.23002`, `8.4.1.21001`, `8.4.1.12002`, `8.4.1.7007`, `8.4.1.6004`, `8.4.1.5002` | `8.4.1.5002`: 2026-12-07; `8.4.1.6004`: 2026-12-08; `8.4.1.7007`: 2026-12-09; `8.4.1.12002`: 2026-12-11; the rest: 2026-12-12 |
| 15 | 2 | `8.4.1.4001`, `8.4.1.3024` | `8.4.1.3024`: 2026-11-26 (trial); `8.4.1.4001`: 2026-11-28 |
| 16 | 3 | `10.2.9.8916`, `10.1.8.7833`, `8.4.1.26001` (on the ftp only; added after the plan was made) | `8.4.1.26001`: 2026-12-12 |

## Log

One row per attempt, newest last. *Status* is `published`, `failed`, `dropped` or `throttled`; say what happened in *Notes*.

| Date | Batch | Versions | Deployment ID | Status | Notes |
|---|---|---|---|---|---|
| 2026-11-26 | 15 (trial) | `8.4.1.3024` | `b6e35435-f3e7-4be7-bda3-ff1614b267cb` | published | First deployment, a single version to check the process. Bundle 957 KB (jar, sources, javadoc, pom; signatures and checksums). Validated; auto-published (`autoPublish`). Confirmed on repo1 on 2026-11-28. |
| 2026-11-28 | 15 | `8.4.1.4001` | `15980231-69ff-4296-8aa1-0a01bd825175` | published | A single version, the oldest undeployed. Checked first that `org.cubrid:cubrid-jdbc` has only `11.3.2.0053`. Validated; auto-published. Confirmed on repo1 on 2026-11-28. |
| 2026-12-07 | 14 | `8.4.1.5002` | `0365dd85-aadf-4bda-bc1e-987c18c51baa` | published | A single version, the oldest undeployed. Checked first that `org.cubrid:cubrid-jdbc` has only `11.3.2.0053`. Bundle 952 KB. Validated; auto-published. Confirmed on repo1 on 2026-12-07. |
| 2026-12-08 | 14 | `8.4.1.6004` | `88e0aeae-1d47-4658-b896-fbb61aab207b` | published | A single version, the oldest undeployed. Checked first that `org.cubrid:cubrid-jdbc` has only `11.3.2.0053`. Bundle 952 KB. Validated; auto-published. Confirmed on repo1 on 2026-12-08. |
| 2026-12-09 | 14 | `8.4.1.7007` | `62f4ae02-c1d0-4124-8373-ef63118a4397` | published | A single version, the oldest undeployed. Checked first that `org.cubrid:cubrid-jdbc` has only `11.3.2.0053`. Bundle 952 KB. Validated; auto-published. Confirmed on repo1 on 2026-12-09. |
| 2026-12-11 | 14 | `8.4.1.12002` | `fff90c19-8452-4944-8c3b-1c0fd0fa5c8e` | published | A single version, the oldest undeployed. Checked first that `org.cubrid:cubrid-jdbc` has only `11.3.2.0053`. Bundle 953 KB. Validated; auto-published. Confirmed on repo1 on 2026-12-11. |
| 2026-12-12 | 13, 14, 16 | `8.4.1.21001`, `8.4.1.23002`, `8.4.1.24002`, `8.4.1.25004`, `8.4.1.26001`, `8.4.1.28003`, `8.4.1.29001`, `8.4.1.30011`, `8.4.1.31007`, `8.4.1.32003` | `4dae080d-3e29-43a1-8522-5347bdd3109d` | published | The 10 oldest undeployed versions, in one deployment. Checked first that `org.cubrid:cubrid-jdbc` has only `11.3.2.0053`. Bundle 9.5 MB. Validated; auto-published. Confirmed on repo1 on 2026-12-12. |
| 2026-12-15 | 12, 13 | `8.4.1.33006`, `8.4.1.34002`, `8.4.1.35003`, `8.4.3.0150`, `8.4.3.1005`, `8.4.3.3001`, `8.4.3.4002`, `8.4.3.5001`, `8.4.3.6001`, `8.4.3.7001` | `76525e16-3bc7-4cb1-8a98-cca9efcd0378` | published | The 10 oldest undeployed versions, in one deployment. Checked first that `org.cubrid:cubrid-jdbc` has only `11.3.2.0053`. Bundle 9.7 MB. Validated; auto-published. Confirmed on repo1 on 2026-12-16. |
| 2026-12-16 | 11, 12 | `8.4.3.8002`, `8.4.3.9001`, `8.4.3.10001`, `8.4.3.11001`, `8.4.4.0227`, `8.4.4.1001`, `8.4.4.3003`, `8.4.4.4007`, `8.4.4.5002`, `8.4.4.6001` | `3e23ab10-feda-466d-9a4c-5c5d9935d5a1` | published | The 10 oldest undeployed versions, in one deployment. Checked first that `org.cubrid:cubrid-jdbc` has only `11.3.2.0053`. Bundle 9.9 MB. Validated; auto-published. Confirmed on repo1 on 2026-12-17. |
| 2026-12-17 | 10, 11 | `8.4.4.7004`, `8.4.4.8004`, `8.4.4.9008`, `8.4.4.10001`, `8.4.4.11004`, `8.4.4.12003`, `8.4.4.13002`, `8.4.4.14008`, `8.4.4.15002`, `8.4.4.16002` | `f4de2038-2153-42b1-bb4a-5fd111dfd3e2` | published | The 10 oldest undeployed versions, in one deployment. Checked first that `org.cubrid:cubrid-jdbc` has only `11.3.2.0053`. Bundle 9.5 MB. Validated; auto-published. Confirmed on repo1 on 2026-12-20. |
| 2026-12-20 | 9, 10 | `8.4.4.17007`, `8.4.4.18002`, `8.4.4.19002`, `9.0.0.0478`, `9.1.0.0212`, `9.2.0.0155`, `9.2.1.0020`, `9.2.3.0005`, `9.2.5.0001`, `9.2.6.0002` | `91498fa6-6da8-493c-9f26-7e05909655b1` | published | The 10 oldest undeployed versions, in one deployment. Checked first that `org.cubrid:cubrid-jdbc` has only `11.3.2.0053`, and that the ftp has no new source jars. Bundle 9.5 MB. Validated; auto-published. Confirmed on repo1 on 2026-12-26. |
| 2026-12-26 | 8, 9 | `9.2.9.0002`, `9.2.10.0001`, `9.2.11.0005`, `9.2.12.0006`, `9.2.13.0003`, `9.2.14.0004`, `9.2.15.0002`, `9.2.16.0003`, `9.2.17.0002`, `9.2.18.0004` | `3bc72805-697e-4ecd-8282-3153880d5b4e` | published | The 10 oldest undeployed versions, in one deployment. Checked first that `org.cubrid:cubrid-jdbc` has only `11.3.2.0053`, that the ftp has no new source jars, and that the batch's source jars still match their recorded SHA-256. Bundle 9.6 MB. Validated; auto-published. Confirmed on repo1 on 2026-12-27. |
| 2026-12-27 | 7, 8 | `9.2.19.0003`, `9.2.20.0003`, `9.2.21.0005`, `9.2.22.0003`, `9.2.23.0002`, `9.2.24.0002`, `9.2.25.0003`, `9.2.26.0004`, `9.2.27.0010`, `9.2.28.0004` | `68be8706-b391-4d46-bb19-0b609c6a305d` | published | The 10 oldest undeployed versions, in one deployment. Checked first that `org.cubrid:cubrid-jdbc` has only `11.3.2.0053`, that neither the ftp nor maven.cubrid.org has new versions, and that the batch's source jars still match their recorded SHA-256. Bundle 9.6 MB. Validated; auto-published. Confirmed on repo1 on 2026-12-29. |
| 2026-12-29 | 6, 7 | `9.2.29.0001`, `9.2.30.0004`, `9.3.0.0206`, `9.3.1.0005`, `9.3.2.0016`, `9.3.3.0014`, `9.3.4.0002`, `9.3.5.0002`, `9.3.6.0002`, `9.3.7.0008` | `1bb6a06d-8a73-40e0-8529-a54a9bf9c2c7` | published | The 10 oldest undeployed versions, in one deployment. Checked first that `org.cubrid:cubrid-jdbc` has only `11.3.2.0053`, that neither the ftp nor maven.cubrid.org has new versions, and that the batch's source jars still match their recorded SHA-256. Bundle 10.1 MB. Validated; auto-published. Confirmed on repo1 on 2026-12-30. |
| 2026-12-30 | 5, 6 | `9.3.8.0003`, `9.3.9.0002`, `10.0.0.1376`, `10.1.0.7663`, `10.1.1.7691`, `10.1.2.7694`, `10.1.3.7765`, `10.1.4.7800`, `10.1.5.7809`, `10.1.6.7817` | `a7eb169f-50cc-4c8c-b984-9aa57c4f266f` | published | The 10 oldest undeployed versions, in one deployment. Checked first that `org.cubrid:cubrid-jdbc` has only `11.3.2.0053`, that neither the ftp nor maven.cubrid.org has new versions, and that the batch's source jars still match their recorded SHA-256. Bundle 10.1 MB. Validated; auto-publishing. Not yet on repo1. |

---
title: "Aspose.Cells Cloud Docker Image Tags"
second_title: "Document"
ArticleTitle: "Aspose.Cells Cloud Docker Image Tags"
linkTitle: "Image Tags"
type: docs
url: /docker/tag-list/
description: "Find the latest Aspose.Cells Cloud Docker image tags for Windows Server (2016‑2022) and Linux. Get pull commands, architecture details, and upgrade notes in one place."
weight: 30
keywords:
  - "Aspose.Cells Cloud Docker Image Tags"
  - "Docker pull commands"
  - "Windows Server Docker tags"
  - "Linux Docker tags"
  - "Aspose.Cells Cloud"
---

Aspose.Cells Cloud provides ready‑to‑run Docker images for Windows Server (2016, 2019, 2022) and Linux.  
Each image is versioned with a **tag** that identifies the product release and the target operating system.  
Use the tags below to pull the exact image you need, and refer to the accompanying pull‑and‑run examples for quick start‑up.

**Prerequisites:** Ensure Docker Engine 20.10 or later is installed and you have a valid Aspose.Cells Cloud license key. The images are built for the specified Windows Server versions or Linux x64.

## Windows Server 2016 Images

| Tags                 | Architecture | Dockerfile                                                                                                                            | Remark                                                                               |
| -------------------- | ------------ | ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| ✅ `ltsc2016.23.5.0` | x64          | Dockerfile not published – see the [release notes](https://github.com/aspose-cells/dockerfiles/tree/main/ltsc2016) for build details. | No newer tag is planned for Windows Server 2016; this is the final released version. |

```bash
docker pull aspose/cells:ltsc2016.23.5.0
docker run -d --name cells-ws2016 -p 8080:80 aspose/cells:ltsc2016.23.5.0
```

Additional resources: [Docker download](/cells/docker/downloads/), [Release notes](/cells/release-notes/), [Prerequisites](/cells/docker-developer-guide/).  
Refer to the [Docker Overview](/cells/docker-developer-guide/) for additional details.

## Windows Server 2019 Images

| Tags                  | Architecture | Dockerfile                                                                                                                            | Remark |
| --------------------- | ------------ | ------------------------------------------------------------------------------------------------------------------------------------- | ------ |
| ✅ `ltsc2019.25.10.0` | x64          | Dockerfile not published – see the [release notes](https://github.com/aspose-cells/dockerfiles/tree/main/ltsc2019) for build details. | —      |

```bash
docker pull aspose/cells:ltsc2019.25.10.0
docker run -d --name cells-ws2019 -p 8080:80 aspose/cells:ltsc2019.25.10.0
```

Additional resources: [Docker download](/cells/docker/downloads/), [Release notes](/cells/release-notes/), [Prerequisites](/cells/docker-developer-guide/).  
Refer to the [Docker Overview](/cells/docker-developer-guide/) for additional details.

## Windows Server 2022 Images

| Tags                  | Architecture | Dockerfile                                                                                                                            | Remark |
| --------------------- | ------------ | ------------------------------------------------------------------------------------------------------------------------------------- | ------ |
| ✅ `ltsc2022.25.10.0` | x64          | Dockerfile not published – see the [release notes](https://github.com/aspose-cells/dockerfiles/tree/main/ltsc2022) for build details. | —      |

```bash
docker pull aspose/cells:ltsc2022.25.10.0
docker run -d --name cells-ws2022 -p 8080:80 aspose/cells:ltsc2022.25.10.0
```

Additional resources: [Docker download](/cells/docker/downloads/), [Release notes](/cells/release-notes/), [Prerequisites](/cells/docker-developer-guide/).  
Refer to the [Docker Overview](/cells/docker-developer-guide/) for additional details.

## Linux Images

| Tags               | Architecture | Dockerfile                                                                                                                         | Remark |
| ------------------ | ------------ | ---------------------------------------------------------------------------------------------------------------------------------- | ------ |
| ✅ `linux.25.10.0` | x64          | Dockerfile not published – see the [release notes](https://github.com/aspose-cells/dockerfiles/tree/main/linux) for build details. | —      |

```bash
docker pull aspose/cells:linux.25.10.0
docker run -d --name cells-linux -p 8080:80 aspose/cells:linux.25.10.0
```

Additional resources: [Docker download](/cells/docker/downloads/), [Release notes](/cells/release-notes/), [Prerequisites](/cells/docker-developer-guide/).  
Refer to the [Docker Overview](/cells/docker-developer-guide/) for additional details.

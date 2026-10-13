# Deploy

**Status: in development.** Integrated SSH/SFTP publishing, Node application deployment and FTP/FTPS targets are not documented as shipped in the checked stable v12.0.1 or alpha v12.2.0-alpha.7 release notes. This page is a status boundary, not a setup guide for a released feature.

| Workstream | Wiki status |
| --- | --- |
| SSH/SFTP publishing | In development; no released-use claim |
| Node application deployment | In development; no released-use claim |
| FTP/FTPS shared-hosting target | In development; no released-use claim |

A source branch, mock-server test, successful compile or passing CI job is not proof that a real server has been configured, that a deployment is live, or that rollback works on every provider. No real-server acceptance is claimed here.

## What you can do without integrated deployment

Use the existing project export workflow and deploy the resulting files through your own hosting tools. Exporting a ZIP, folder or HTML file does not upload it or create hosting. Inspect the export, especially local links and asset paths.

## Before any future server publish

Check the release-specific target support and setup guide. Review the destination, changed files, credentials boundary, transport security, remote changes and rollback conditions. Creating a server or using a hosting plan can cost money; Somnia's MIT license does not make hosting free.

This wiki does not publish speculative command names, server bootstrap scripts or promises about availability. A user-facing tutorial should be added only when the release, installer support and acceptance limits can be cited.

[Releases](https://github.com/philppplik/somnia/releases) · [[Roadmap and Releases]] · [[Frameworks]]
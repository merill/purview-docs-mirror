---
title: Work with processing errors in eDiscovery (Premium) | Microsoft Learn
description: Overview about processing various forms of data in eDiscovery (Premium).
canonicalUrl: https://learn.microsoft.com/en-us/purview/ediscovery-processing-data-for-case
platformId: 4b2ff18a-ab15-65be-d2af-6a0742dace89
locale: en-us
uhfHeaderId: MSDocsHeader-Purview
page_type: conceptual
author: ninacchen
ms.author: ninachen
breadcrumb_path: /purview/breadcrumb/toc.json
feedback_system: Standard
f1.keywords: NOCSH
ms.date: 2024-10-31T00:00:00Z
ROBOTS: NOINDEX, NOFOLLOW
audience: Admin
ms.topic: overview
ms.service: purview
ms.subservice: purview-ediscovery
search.appverid:
- MOE150
- MET150
ms.custom: seo-marvel-apr2020
ms.collection:
- purview-compliance
- ediscovery
document_id: 9cfdd7ee-9d9c-51fa-1774-c13751dd039a
document_version_independent_id: 9cfdd7ee-9d9c-51fa-1774-c13751dd039a
original_content_git_url: https://github.com/MicrosoftDocs/Purview-pr/blob/live/Purview/ediscovery-processing-data-for-case.md
site_name: Docs
depot_name: MSDN.Purview
schema: Conceptual
toc_rel: toc.json
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: ediscovery-processing-data-for-case
moniker_range_name: ''
source_path: Purview/ediscovery-processing-data-for-case.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/Purview-pr/blob/live/Purview/ediscovery-processing-data-for-case.md
---

# Work with processing errors in eDiscovery (Premium)

Caution

Microsoft retired all classic eDiscovery experiences on August 31, 2025. This retirement includes classic [Content Search](ediscovery-content-search-overview), classic [eDiscovery (Standard)](ediscovery-standard-get-started), and classic [eDiscovery (Premium)](ediscovery-overview).

The guidance in this article only applies to organizations hosted in Microsoft 365 operated by 21Vianet (China). If your organization isn't hosted by 21Vianet, use the guidance for the [new eDiscovery experience](edisc) in the [Microsoft Purview portal](https://purview.microsoft.com).

*Processing* is the process of file identification, expansion of embedded documents and attachments, text extraction, and Optical Character Recognition (OCR) of image files and the subsequent indexing of that content.

When you add custodians and non-custodian data sources to a case on the **Sources** tab, all partially indexed items from Microsoft 365 are processed to make them fully searchable. Likewise, when content is added to a review set from both Microsoft 365 and non-Microsoft 365 data sources, this content is also processed.

The **Processing** tab in eDiscovery (Premium) provides insight into the status of Advanced indexing for different processing scenarios.

For more information, see the following articles:

- [Advanced indexing of custodian data](ediscovery-indexing-custodian-data)
- [Error remediation when processing data](ediscovery-error-remediation-when-processing-data)
- [Single item error remediation](ediscovery-single-item-error-remediation)
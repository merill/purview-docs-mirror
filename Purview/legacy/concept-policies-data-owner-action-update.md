---
title: Role definitions SQL Performance Monitor and SQL Security Auditor supported only from DevOps policies experience | Microsoft Learn
description: This guide discusses actions that have been retired from Data owner policies experience and are now supported only from the DevOps policies experience.
canonicalUrl: https://learn.microsoft.com/en-us/purview/legacy/concept-policies-data-owner-action-update
platformId: debf6e79-f614-39e9-7fe3-27ea6033cb1b
locale: en-us
uhfHeaderId: MSDocsHeader-Purview
page_type: conceptual
author: nickjrobinson
ms.author: nickrob
breadcrumb_path: /purview/breadcrumb/toc.json
feedback_system: Standard
ms.reviewer: vlrodrig
ms.service: purview
ms.subservice: purview-data-governance-classic
ms.topic: article
ms.date: 2026-10-13T00:00:00Z
ai-usage: ai-assisted
ms.custom: msecd-doc-authoring-1030
document_id: 8b0b07b2-a3a0-2f33-4181-ae5f718a56ec
document_version_independent_id: 8b0b07b2-a3a0-2f33-4181-ae5f718a56ec
original_content_git_url: https://github.com/MicrosoftDocs/Purview-pr/blob/live/Purview/legacy/concept-policies-data-owner-action-update.md
site_name: Docs
depot_name: MSDN.Purview
schema: Conceptual
toc_rel: ../toc.json
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: legacy/concept-policies-data-owner-action-update
moniker_range_name: ''
source_path: Purview/legacy/concept-policies-data-owner-action-update.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/Purview-pr/blob/live/Purview/legacy/concept-policies-data-owner-action-update.md
---

# Role definitions SQL Performance Monitor and SQL Security Auditor supported only from DevOps policies experience

Important

**Retirement of Microsoft Purview data governance capabilities only**

Microsoft Purview Unified Catalog and classic Microsoft Purview data governance capabilities (formerly Azure Purview) are being retired. **Microsoft Purview as a whole is not being retired. Microsoft Purview data security and compliance capabilities are not affected by this announcement, and Microsoft will continue investing in them.**

Microsoft is consolidating its **data governance** capabilities in Microsoft Fabric. New Microsoft Purview data governance accounts can no longer be created, and existing data governance capabilities will remain in maintenance mode through November 12, 2027.

For retirement timelines, transition guidance, and recommended next steps, see the [Microsoft Purview data governance retirement announcement](https://aka.ms/DG-Deprecation).

Note

Microsoft Purview Data Catalog (classic), Data Health Insights (classic), and Purview Workflow (classic) are no longer taking on new customers and these services, previously Azure Purview, are now in customer support mode.

This guide discusses actions that have been retired from Data owner policies experience and are now supported only from the DevOps policies experience.

## Important considerations

The following two actions that were previously available in the Microsoft Purview Data owner policies experience are now supported only from the Microsoft Purview DevOps policies, which is a more focused experience.

- SQL Performance Monitor
- SQL Security Auditor

If you currently have Data owner policies with these actions we encourage you to give the DevOps policies experience a try. Creating new policies or editing existing policies that involve these two actions is now unsupported from the Data owner experience.
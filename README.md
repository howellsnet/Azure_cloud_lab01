# Lab 01: Hosting a Static Website in Azure

![Azure](https://img.shields.io/badge/Cloud-Microsoft%20Azure-0078D4)
![Level](https://img.shields.io/badge/Level-Beginner-green)
![Time](https://img.shields.io/badge/Time-30%20minutes-lightgrey)

**Author:** Howells Ekwueme

## Overview

This lab deploys a public website using the static website feature of Azure Blob Storage. There are no servers to build or patch: Azure runs the infrastructure, and I supply the content.

**Skills demonstrated**

- Organizing Azure resources with a resource group
- Creating and configuring a storage account
- Enabling static website hosting (PaaS, serverless)
- Publishing and validating web content
- Cleaning up resources to control cost

## Business Problem and Solution

**Problem:** An organization needs to publish web content, such as a product page, event site or documentation portal, quickly, affordably and reliably without running its own servers.

**Solution:** Azure Blob Storage static website hosting serves the content from a managed platform.

| Business need | How this solution helps |
|---|---|
| Control cost | No virtual machine runs around the clock; charges are mainly for storage, operations and outbound data. |
| Launch quickly | Enabling one setting and uploading a file puts a page online. |
| Reduce maintenance | Azure patches and runs the underlying platform. |
| Handle growth | Traffic increases can be absorbed without adding servers. |
| Reduce attack surface | There is no server operating system to secure, though account access and content still need protection. |

**Limitations:** This approach serves static content only (HTML, CSS, JavaScript and images). Features such as logins or payments need other services, for example Azure Functions and a database. A production site would likely also need a custom domain, caching, monitoring and possibly geo-redundant storage, because LRS keeps copies in a single datacenter.

## Architecture

```mermaid
flowchart LR
    User([User's browser])

    subgraph Azure["Azure subscription"]
        subgraph RG["Resource group: rg-lab01-yourname (East US)"]
            subgraph SA["Storage account: stlab01yourname (Standard, LRS)"]
                Endpoint["Static website endpoint<br/>*.web.core.windows.net"]
                Web[("$web container<br/>index.html")]
            end
        end
    end

    Admin([Administrator])

    User -- "1. HTTPS request" --> Endpoint
    Endpoint -- "2. Reads file" --> Web
    Endpoint -- "3. Returns page" --> User
    Admin -. "Configures and uploads via Azure Portal" .-> SA
```

The storage account's public endpoint receives the request, reads the file from the `$web` container, and returns it to the browser.

## Prerequisites

- An active Azure subscription (Free Tier is fine)
- Permission to create resource groups and storage accounts
- A text editor, such as VS Code, Notepad or TextEdit

## Resource Naming

Replace `yourname` with your own identifier.

| Resource | Value |
|---|---|
| Resource group | `rg-lab01-yourname` |
| Storage account | `stlab01yourname` |
| Region | East US |

> Storage account names must be globally unique, 3–24 characters, and contain only lowercase letters and numbers.

## Implementation

### 1. Create the resource group

1. Sign in to the [Azure Portal](https://portal.azure.com).
2. Search for **Resource groups** and select **+ Create**.
3. Choose your subscription, enter `rg-lab01-yourname`, and select **(US) East US**.
4. Select **Review + create**, then **Create**.

### 2. Create the storage account

1. Search for **Storage accounts** and select **+ Create**.
2. On the **Basics** tab, enter:
   - **Resource group:** `rg-lab01-yourname`
   - **Storage account name:** `stlab01yourname`
   - **Region:** (US) East US
   - **Performance:** Standard
   - **Redundancy:** Locally-redundant storage (LRS)
3. Select **Review + create**, then **Create** once validation passes.
4. Select **Go to resource**.

### 3. Enable static website hosting

1. In the storage account menu, under **Data management**, select **Static website**.
2. Set it to **Enabled**.
3. Set **Index document name** to `index.html`.
4. Set **Error document path** to `404.html`.
5. Select **Save**, then copy the **Primary endpoint** URL.

### 4. Create the website file

Save the following as `index.html`:

```html
<!DOCTYPE html>
<html>
<head>
    <title>My First Cloud Site</title>
    <style>
        body { font-family: sans-serif; text-align: center; margin-top: 50px; background-color: #f0f0f0; }
        h1 { color: #0078d4; }
    </style>
</head>
<body>
    <h1>Hello from the Cloud!</h1>
    <p>This site is hosted on Azure Blob Storage.</p>
    <p>Deployed by: [Your Name]</p>
</body>
</html>
```

**Optional:** create a simple `404.html` to serve as a custom error page.

### 5. Upload the content

1. In the storage account menu, under **Data storage**, select **Containers**.
2. Open the `$web` container, which Azure created automatically.
3. Select **Upload**, choose `index.html` (and `404.html` if you made one), then select **Upload**.

## Validation

Open the Primary endpoint URL in a new browser tab.

**Expected result:** the page displays "Hello from the Cloud!"

## Security Considerations

- **Everything in `$web` is public** through the website endpoint. Never upload secrets, keys or private data there.
- **The website endpoint has no authentication**, even if anonymous blob access is disabled on the account.
- **Keep "Secure transfer required" enabled** so the site is served only over HTTPS.
- **Limit who can change content** by granting least-privilege Azure roles.
- **For production**, consider a CDN such as Azure Front Door (custom domain, caching, web application firewall) and enable logging.

## Troubleshooting

| Issue | Resolution |
|---|---|
| "404 - The requested content does not exist" | Confirm the file is named exactly `index.html` (case-sensitive) and is in the `$web` container. |
| "Storage account name is already taken" | Add numbers to the name, for example `stlab01yourname99`. |

## Cleanup

Deleting the resource group permanently removes everything inside it.

1. Go to **Resource groups** and open `rg-lab01-yourname`.
2. Select **Delete resource group**.
3. Type the name to confirm, then select **Delete**.

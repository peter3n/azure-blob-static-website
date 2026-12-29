# Hosting a public static website on Azure Blob Storage

**[Watch the lab walkthrough](https://www.loom.com/share/9894f5e426a146c7b6b408fd0b4ae883)**

## Table of Contents

- [Project Overview](#project-overview)
- [Skills Demonstrated](#skills-demonstrated)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Resource Configuration](#resource-configuration)
- [Deployment Steps](#deployment-steps)
  - [Step 1 — Create the Resource Group](#step-1--create-the-resource-group)
  - [Step 2 — Create the Storage Account](#step-2--create-the-storage-account)
  - [Step 3 — Enable Static Website Hosting](#step-3--enable-static-website-hosting)
  - [Step 4 — Create the Website Files](#step-4--create-the-website-files)
  - [Step 5 — Upload Website Content](#step-5--upload-website-content)
  - [Step 6 — Verify the Deployment](#step-6--verify-the-deployment)
- [Lab Results](#lab-results)
- [Troubleshooting](#troubleshooting)
- [Cleanup](#cleanup)
- [Lessons Learned](#lessons-learned)
- [Additional Security Considerations](#additional-security-considerations)
- [References](#references)

## Project Overview

I deployed a static website for a fictional hiking company so visitors could check trail details, departure times, and prices without signing in. I used Azure Blob Storage because the company only needed to publish a few pages. There was no application server to provision or maintain.

I enabled static website hosting, uploaded the homepage and custom error page to `$web`, and tested both through the primary website endpoint.

## Skills Demonstrated

- Azure Blob Storage
- Azure storage account configuration
- Azure resource group management
- Static website hosting
- Blob container management
- Website deployment and validation
- Custom HTTP 404 error handling

## Architecture

```mermaid
flowchart TD
    Visitor["Visitor's browser"] -->|"HTTPS GET"| Site
    Publisher["Authorized publisher"] -->|"Upload via Azure portal"| Blob
    subgraph Storage["Azure Storage account · West US"]
        Site["Public static website endpoint"] -->|"Read site content"| Web
        Blob["Blob service"] -->|"Write site content"| Web
        Web["$web container"] --> Home["index.html"]
        Web --> Error["404.html"]
    end
```

I uploaded the HTML files to the `$web` container through the Azure portal. Visitors open the website URL in a browser. Azure serves `index.html` for the homepage and `404.html` when a requested page is missing.

## Prerequisites

You need an active Azure subscription, a browser, and a plain text editor. Your Azure account needs permission to create a resource group and storage account, enable static website hosting, and upload blobs.

## Resource Configuration

Replace `[yourname]` in both names with your first name in lowercase. Leave out spaces, punctuation, and brackets. The full storage account name must be 3–24 characters long and use only lowercase letters and numbers.

| Setting | Value |
| --- | --- |
| Resource group | `rg-lab01-[yourname]` |
| Storage account name | `stlab01[yourname]` |
| Region | West US |
| Preferred storage type | Choose the Blob storage option (listed with Azure Data Lake Storage Gen2) |
| Performance | Standard |
| Redundancy | Locally redundant storage (LRS) |
| Website container | `$web` |
| Index document | `index.html` |
| Error document | `404.html` |

## Deployment Steps

### Step 1 — Create the Resource Group

1. In the [Azure portal](https://portal.azure.com/), navigate to **Resource groups → Create**.
2. Select your subscription, name the resource group `rg-lab01-[yourname]`, and select **West US**.
3. Select **Review + create → Create**.

### Step 2 — Create the Storage Account

1. In **Resource Manager**, select **All resources → + Create**. Search for **Storage account** and select **Create**.
2. Select the same subscription and resource group `rg-lab01-[yourname]`. Enter `stlab01[yourname]` with your own suffix. The name must be globally unique.
3. Choose **West US**, the **Blob storage** option, **Standard** performance, and **Locally redundant storage (LRS)**.
4. Select **Review + create → Create**. When deployment finishes, select **Go to resource**.

LRS keeps copies within one physical location. That was sufficient for this short-lived lab because the two pages were easy to redeploy.

### Step 3 — Enable Static Website Hosting

1. In the storage account, open **Data management → Static website**. You can also find **Static website** under **Overview → Capabilities**. Select **Enabled**.
2. Set **Index document name** to `index.html`.
3. Set **Error document path** to `404.html`.
4. Select **Save** and copy the **Primary endpoint** URL. Use the website URL ending in `.web.core.windows.net/` for this lab. The Blob service URL ending in `.blob.core.windows.net/` serves a different purpose.

Azure creates the `$web` container when you enable hosting. Setting the document names tells Azure which files to serve. You still need to upload both files.

### Step 4 — Create the Website Files

1. Open [index.html](./index.html) and copy the homepage code into a plain text editor. Save it as `index.html`.
2. Open [404.html](./404.html) and copy the custom error page into a second file. Save it as `404.html`.

Keep both filenames lowercase. If your editor adds `.txt` automatically, choose **All files** when saving.

### Step 5 — Upload Website Content

1. In the storage account, open **Data storage → Containers → `$web` → Upload**.
2. Select `index.html` and `404.html`, then select **Upload**.
3. Confirm that both files appear at the root of `$web` without a folder prefix.

### Step 6 — Verify the Deployment

1. Open a new browser tab.
2. Paste the **Primary endpoint** URL you copied when you enabled static website hosting and press Enter.
3. Confirm that the homepage loads and displays the hiking schedule.

**Optional 404 check.** In the address bar, keep the primary endpoint Azure gave you and add `missing-trail.html` after the final slash. Press Enter. With the sample files, you should see **Page not found**. Select **Return to weekend hikes** to confirm the link takes you back to the homepage.

## Lab Results

| Test | Observed result |
| --- | --- |
| Static website deployment | Azure provided a primary website endpoint. |
| Homepage access | The primary endpoint displayed the hiking schedule. |
| Missing page | A request for a nonexistent page displayed the custom 404 page. |

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| The storage account name is unavailable | Storage account names must be globally unique. Try adding a few digits after your name. |
| The homepage returns 404 | Confirm you used the website endpoint and uploaded `index.html` at the root of `$web`. Check for `Index.html` or a hidden `.txt` extension. |
| A missing page shows Azure's default error | Match the saved error document path to the uploaded `404.html` filename, including capitalization. |
| The browser downloads a page instead of displaying it | Open the affected file in `$web` and check its **Content-Type** property. Set it to `text/html` and save. |
| The account opens in the portal but uploads fail | If using Microsoft Entra ID, verify the publisher has blob write permissions on `$web`. Reader alone only provides management visibility. |

## Cleanup

Open **Resource groups** and select the lab group. Review its contents before deleting anything. If the group contains only disposable lab resources, select **Delete resource group**, enter its name, and confirm. If the group is shared, remove only the dedicated lab storage account after confirming its contents are no longer needed.

## Lessons Learned

- **Azure manages the web infrastructure.** I could publish the hiking schedule as HTML without setting up a virtual machine or maintaining web server software.
- **Enabling hosting and publishing content are separate steps.** Azure created the `$web` container and provided a website endpoint when I enabled hosting. I still had to upload the HTML files and match their names to the website settings.
- **The website endpoint determines what visitors see.** Opening the root URL showed how Azure uses `index.html` as the default page. Requesting a missing trail page showed how Azure uses `404.html` for broken links.

## Additional Security Considerations

The lab focused on hosting a static website. For a team deployment, I would also review which files are public, who can change them, and how visitors connect.

**Public content.** The website endpoint serves files anonymously. A file can be reachable even if no page links to it. Keep customer lists, credentials, and internal documents out of `$web`. Changing the container's anonymous access level to private does not make the static website endpoint private.

**Publishing access.** I would use Microsoft Entra ID and assign **Storage Blob Data Contributor** at the `$web` container scope to publishers who need to upload, replace, and delete files. For portal navigation, publishers also need at least **Reader** on the storage account or an inherited equivalent.

**Transport.** Azure Storage enables **Secure transfer required** by default, enforcing HTTPS. HTTPS uses TLS to encrypt the connection and protect prices, schedules, and links from tampering in transit.

## References

- Microsoft Learn · [Host a static website in Azure Storage](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blob-static-website-how-to)
- Microsoft Learn · [Require secure transfer for Azure Storage](https://learn.microsoft.com/en-us/azure/storage/common/storage-require-secure-transfer)
- Microsoft Learn · [Static website hosting in Azure Storage](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blob-static-website)
- Microsoft Learn · [Assign an Azure role for access to blob data](https://learn.microsoft.com/en-us/azure/storage/blobs/assign-azure-role-data-access)

## Author & Lab Details

**Author:** Peter Navarro III · [LinkedIn](https://www.linkedin.com/in/peter-navarro-iii/)<br>
**Lab Reference:** Lab 01 — Hosting Your First Static Website in Azure<br>
**Difficulty:** Beginner | **Time to Complete:** ~30 minutes

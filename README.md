# Hosting a public static website on Azure Blob Storage

I deployed a static website for a fictional hiking company so visitors could check trail details, departure times, and prices without signing in. I used Azure Blob Storage because the company only needed to publish a few pages. There was no application server to provision or maintain.

I enabled static website hosting, uploaded the homepage and custom error page to `$web`, and tested both through the primary website endpoint.

## Video Walkthrough

[▶ Watch the Azure Blob Storage Static Website Deployment](https://www.loom.com/share/9894f5e426a146c7b6b408fd0b4ae883)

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

## Reproduce the deployment

You need an active Azure subscription, a browser, and a plain text editor. Your Azure account needs permission to create a resource group and storage account, enable static website hosting, and upload blobs.

### 1. Create the Azure resources

Choose a short suffix made of lowercase letters and numbers. Replace `peter123` in both example names below. The full storage account name must be globally unique and contain 3–24 lowercase letters or digits.

1. In the [Azure portal](https://portal.azure.com/), open **Resource groups → Create**.
2. Select your subscription, enter `rg-lab01-peter123` with your chosen suffix, and select **West US**. Select **Review + create → Create**.
3. Open **Storage accounts → Create**. Select the same subscription and use the following settings.

| Setting | Value |
| --- | --- |
| Resource group | Select the group you just created |
| Storage account name | `stlab01peter123` with your chosen suffix |
| Region | West US |
| Preferred storage type | Choose the Blob storage option (listed with Azure Data Lake Storage Gen2) |
| Performance | Standard |
| Redundancy | Locally redundant storage (LRS) |

LRS keeps copies within one physical location. That was sufficient for this short-lived lab because the two pages were easy to redeploy.

Select **Review + create → Create**. When deployment finishes, select **Go to resource**.

### 2. Enable static website hosting

1. In the storage account, open **Data management → Static website**. You can also find **Static website** under **Overview → Capabilities**. Select **Enabled**.
2. Set **Index document name** to `index.html`.
3. Set **Error document path** to `404.html`.
4. Select **Save** and copy the **Primary endpoint** URL. Use the website URL ending in `.web.core.windows.net/` for this lab. The Blob service URL ending in `.blob.core.windows.net/` serves a different purpose.

Azure creates the `$web` container when you enable hosting. Setting the document names tells Azure which files to serve. You still need to upload both files.

### 3. Publish the pages

Copy each example into a separate plain text file. Save each one with the exact lowercase filename shown. If your editor adds `.txt` automatically, choose **All files** when saving.

**`index.html`**

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Weekend hikes</title>
  </head>
  <body>
    <main>
      <h1>Weekend hikes</h1>
      <h2>Oak Ridge Trail</h2>
      <p>Join us Saturday at 8:00 AM for a guided 4-mile hike.</p>
      <p>Meet at the north trailhead. Cost is $25 per person.</p>
    </main>
  </body>
</html>
```

**`404.html`**

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Page not found</title>
  </head>
  <body>
    <main>
      <h1>Page not found</h1>
      <p>We couldn't find that trail page.</p>
      <a href="/">Return to weekend hikes</a>
    </main>
  </body>
</html>
```

In the storage account, open **Data storage → Containers → `$web` → Upload**. Select both files and upload them directly to the container root. Confirm that the two filenames appear without a folder prefix.

## Verify the deployment

1. Open a new browser tab.
2. Paste the **Primary endpoint** URL you copied when you enabled static website hosting and press Enter.
3. Confirm that the homepage loads and displays the hiking schedule.

**Optional 404 check.** Append `missing-trail.html` after the final slash of your primary endpoint URL. For example, if Azure gave you `https://stlab01peter123.z13.web.core.windows.net/`, you would open the following URL.

```text
https://stlab01peter123.z13.web.core.windows.net/missing-trail.html
```

Use your own hostname. With the sample files, you should see **Page not found**. Select **Return to weekend hikes** to open the homepage. The link uses `href="/"` to return to the root of the same website.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| The storage account name is unavailable | Choose a different suffix. Names are shared across Azure subscriptions. |
| The homepage returns 404 | Confirm you used the website endpoint and uploaded `index.html` at the root of `$web`. Check for `Index.html` or a hidden `.txt` extension. |
| A missing page shows Azure's default error | Match the saved error document path to the uploaded `404.html` filename, including capitalization. |
| The browser downloads a page instead of displaying it | Open the affected file in `$web` and check its **Content-Type** property. Set it to `text/html` and save. |
| The account opens in the portal but uploads fail | If using Microsoft Entra ID, verify the publisher has blob write permissions on `$web`. Reader alone only provides management visibility. |

## Clean up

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

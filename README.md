# Web Application with Azure App Service and Azure Storage

A Python Flask web app hosted on Azure App Service, integrated with Azure Blob Storage and Azure Files for file uploads and shared configuration.

**Tech stack:** Azure App Service, Azure Blob Storage, Azure Files, Python Flask, SAS Tokens

---

# 1. Project Overview

This document provides comprehensive technical documentation for Project
3, which involves developing and deploying a Python Flask web
application hosted on Azure App Service, integrated with Azure Blob
Storage and Azure Files for data storage and management.

The project demonstrates the use of Microsoft Azure cloud services to
build a scalable, secure web application capable of handling file
uploads, cloud-based storage operations, and content management.

**Key Technologies Used:**

-   Azure App Service (Linux, B1 tier) for web application hosting

-   Azure Blob Storage for storing user-uploaded files and application
    data

-   Azure Files (SMB Classic file share) for shared configuration files

-   Python Flask framework for the web application backend

-   Azure Storage Access Keys and Shared Access Signatures (SAS) for
    secure access

# 2. Resource Group Setup

A dedicated resource group named RG-WebApp-Project3 was created in the
Canada Central region to house all project resources. This logical
grouping allows for unified management, monitoring, and cost tracking of
all related Azure services.

## 2.1 Resource Group Details

  --------------------- -------------------------------------------------
  **Resource Group**    RG-WebApp-Project3

  **Location**          Canada Central

  **Subscription**      Azure Subscription 1

  **Subscription ID**   REDACTED-SUBSCRIPTION-ID

  **Deployments**       1 Deploying, 2 Succeeded

  **Resources**         project3-fileapp (App Service), shahid (App
                        Service Plan)
  --------------------- -------------------------------------------------

![Figure 1: RG-WebApp-Project3 Resource Group showing App Service and
App Service Plan
resources](media/image1.png "Figure 1: RG-WebApp-Project3 Resource Group showing App Service and App Service Plan resources")

*Figure 1: RG-WebApp-Project3 Resource Group showing App Service and App
Service Plan resources*

# 3. Azure App Service Configuration

An Azure App Service plan and a Web App were provisioned to host the
Python Flask application. The B1 pricing tier was selected to provide
dedicated compute resources suitable for the application\'s needs while
remaining cost-effective.

## 3.1 App Service Plan

The App Service Plan named \"shahid\" was configured with the following
specifications:

  --------------------- -------------------------------------------------
  **Plan Name**         shahid

  **Resource Group**    rg-webapp-project3

  **Pricing Tier**      B1 (Basic)

  **Operating System**  Linux

  **Location**          Canada Central

  **Status**            Ready

  **Instance Count**    1

  **Zone Redundant**    Disabled
  --------------------- -------------------------------------------------

![Figure 2: App Service Plan \"shahid\" overview showing CPU, Memory,
and Data In
metrics](media/image2.png "Figure 2: App Service Plan "shahid" overview showing CPU, Memory, and Data In metrics")

*Figure 2: App Service Plan \"shahid\" overview showing CPU, Memory, and
Data In metrics*

## 3.2 Web Application (project3-fileapp)

The Web App \"project3-fileapp\" was deployed within the App Service
Plan. It runs Python 3.12 with Flask as the web framework. The
application is accessible via its default Azure domain.

  --------------------- ----------------------------------------------------------------------
  **App Name**          project3-fileapp

  **Resource Group**    rg-webapp-project3

  **Status**            Running

  **Runtime Stack**     Python 3.12

  **Operating System**  Linux

  **App Service Plan**  shahid (B1: 1)

  **Publishing Model**  Code

  **Default Domain**    project3-fileapp-crg3apaufva9fag3.canadacentral-01.azurewebsites.net
  --------------------- ----------------------------------------------------------------------

![Figure 3: Azure Web App \"project3-fileapp\" overview with domain and
configuration
details](media/image3.png "Figure 3: Azure Web App "project3-fileapp" overview with domain and configuration details")

*Figure 3: Azure Web App \"project3-fileapp\" overview with domain and
configuration details*

# 4. Web Application Development

The web application was developed using Python Flask, a lightweight and
flexible web framework. The application provides a file upload interface
that integrates directly with Azure Blob Storage, allowing users to
upload files which are then stored in the cloud.

## 4.1 Application Features

-   File upload form using HTML and Flask\'s file handling capabilities

-   Integration with Azure Blob Storage SDK for uploading files to the
    \"useruploads\" container

-   Integration with Azure Files for accessing shared configuration and
    application files

-   Environment variable-based configuration for Azure Storage
    connection strings

## 4.2 Local Development and Testing

The Flask application was first tested locally at http://127.0.0.1:8080
to verify the template rendering and file upload functionality before
deployment to Azure. The local test confirmed that the Flask template
was functional and the upload button was operational.

![Figure 4: Flask application running locally at 127.0.0.1:8080 -
template confirmed working with file upload
UI](media/image4.png "Figure 4: Flask application running locally at 127.0.0.1:8080 - template confirmed working with file upload UI")

*Figure 4: Flask application running locally at 127.0.0.1:8080 -
template confirmed working with file upload UI*

## 4.3 Deployment to Azure App Service

After successful local testing, the application was deployed to Azure
App Service. The deployment process involved packaging the Flask
application code and pushing it to the Azure Web App. During initial
deployment, the app service showed a 403 \"Web app is stopped\" error,
which is a normal transitional state during deployment and
configuration.

![Figure 5: Azure App Service 403 error during initial deployment
phase - expected transitional state at
project3-fileapp.azurewebsites.net](media/image5.png "Figure 5: Azure App Service 403 error during initial deployment phase - expected transitional state at project3-fileapp.azurewebsites.net")

*Figure 5: Azure App Service 403 error during initial deployment phase -
expected transitional state at project3-fileapp.azurewebsites.net*

# 5. Azure Storage Account Configuration

An Azure Storage account named \"shahidstorage1997\" was created within
the RG-WebApp-Project3 resource group. This StorageV2 (general purpose
v2) account serves as the central storage service for the web
application.

## 5.1 Storage Account Properties

  --------------------- -------------------------------------------------
  **Storage Account     shahidstorage1997
  Name**                

  **Resource Group**    RG-WebApp-Project3

  **Location**          Canada Central

  **Account Kind**      StorageV2 (general purpose v2)

  **Performance**       Standard

  **Replication**       Locally Redundant Storage (LRS)

  **Provisioning        Succeeded
  State**               

  **Disk State**        Available

  **Secure Transfer**   Enabled (HTTPS only)

  **Minimum TLS         Version 1.2
  Version**             

  **Public Network      Enabled from all networks
  Access**              

  **Blob Anonymous      Disabled
  Access**              

  **Default Access      Hot
  Tier**                

  **Blob Soft Delete**  Enabled (7 days)

  **Container Soft      Enabled (7 days)
  Delete**              
  --------------------- -------------------------------------------------

![Figure 6: Azure Storage Account \"shahidstorage1997\" overview showing
resource group and
configuration](media/image6.png "Figure 6: Azure Storage Account "shahidstorage1997" overview showing resource group and configuration")

*Figure 6: Azure Storage Account \"shahidstorage1997\" overview showing
resource group and configuration*

![Figure 7: Storage account properties showing Blob service settings,
Security configuration, and Networking
options](media/image7.png "Figure 7: Storage account properties showing Blob service settings, Security configuration, and Networking options")

*Figure 7: Storage account properties showing Blob service settings,
Security configuration, and Networking options*

# 6. Azure Blob Storage Configuration

Azure Blob Storage was configured within the storage account to manage
all unstructured data for the web application. Two containers were
created with private access levels to ensure data security.

## 6.1 Blob Containers

  --------------------- -------------------------------------------------
  **Container 1**       \$logs --- System logs container (Private)

  **Container 2**       useruploads --- User-uploaded files container
                        (Private)

  **Anonymous Access**  Disabled on both containers

  **Lease State**       Available
  --------------------- -------------------------------------------------

![Figure 8: Blob Storage containers listing showing \"\$logs\" and
\"useruploads\" containers with Private
access](media/image8.png "Figure 8: Blob Storage containers listing showing "$logs" and "useruploads" containers with Private access")

*Figure 8: Blob Storage containers listing showing \"\$logs\" and
\"useruploads\" containers with Private access*

## 6.2 User Uploads Container --- Initial State

The \"useruploads\" container was initially populated with three test
files uploaded via the Flask application. These files demonstrate the
end-to-end upload functionality between the web application and Azure
Blob Storage.

  --------------------- -------------------------------------------------
  **File 1**            guide_ShahidPatel\... (Block Blob, 180 B, Hot)

  **File 2**            manual_ShahidPat\... (Block Blob, 190 B, Hot)

  **File 3**            projectinfo_Shahid\... (Block Blob, 178 B, Hot)

  **Access Tier**       Hot (Inferred)

  **Authentication**    Access Key
  --------------------- -------------------------------------------------

![Figure 9: \"useruploads\" container with initial 3 uploaded files
(guide, manual,
projectinfo)](media/image9.png "Figure 9: "useruploads" container with initial 3 uploaded files (guide, manual, projectinfo)")

*Figure 9: \"useruploads\" container with initial 3 uploaded files
(guide, manual, projectinfo)*

## 6.3 User Uploads Container --- After Additional Upload

Following the deployment and testing phase, an additional file
(index.html) was uploaded to the \"useruploads\" container via the
application, bringing the total to 4 blobs. This confirms the
application\'s file upload functionality is working as intended.

  --------------------- -------------------------------------------------
  **File 1**            guide_ShahidPatel\... (Block Blob, 180 B)

  **File 2**            index.html (Block Blob, 330 B)

  **File 3**            manual_ShahidPat\... (Block Blob, 190 B)

  **File 4**            projectinfo_Shahid\... (Block Blob, 178 B)
  --------------------- -------------------------------------------------

![Figure 10: \"useruploads\" container updated with 4 blobs after
index.html was uploaded through the
application](media/image10.png "Figure 10: "useruploads" container updated with 4 blobs after index.html was uploaded through the application")

*Figure 10: \"useruploads\" container updated with 4 blobs after
index.html was uploaded through the application*

# 7. Azure Files Integration

An Azure Files share named \"sharedfiles\" was configured as an SMB
Classic file share within the storage account. This share is used to
store shared application configuration files that can be accessed by the
web application at runtime.

## 7.1 Azure Files Share Details

  --------------------- -------------------------------------------------
  **Share Name**        sharedfiles

  **Type**              SMB Classic file share

  **Storage Account**   shahidstorage1997

  **Resource Group**    RG-WebApp-Project3

  **Location**          Canada Central

  **Maximum Storage**   102,400 GiB

  **Used Storage**      0 GiB

  **Access Tier**       Transaction Optimized

  **Snapshots**         0 snapshots
  --------------------- -------------------------------------------------

*[Screenshot of storage account access keys omitted from this repository for security reasons — access keys and connection strings should never be published publicly.]*

Three application files were successfully uploaded to the Azure Files
share as part of the configuration setup:

-   guide_ShahidPatel.docx.txt --- 180 B / 180 B (Completed)

-   manual_ShahidPatel.pdf.txt --- 190 B / 190 B (Completed)

-   projectinfo_ShahidPatel.txt --- 178 B / 178 B (Completed)

![Figure 12: Azure Files \"sharedfiles\" share with completed file
uploads showing all three configuration
files](media/image9.png "Figure 12: Azure Files "sharedfiles" share with completed file uploads showing all three configuration files")

*Figure 12: Azure Files \"sharedfiles\" share with completed file
uploads showing all three configuration files*

# 8. Security Configuration

Comprehensive security measures were implemented to protect the Azure
Storage resources and web application data.

## 8.1 Access Keys and Connection Strings

The storage account \"shahidstorage1997\" uses two access keys (key1 and
key2) for authentication. These keys are used by the Flask application
via environment variables to securely connect to Azure Blob Storage and
Azure Files without embedding credentials in code.

-   Key rotation reminder was set up to ensure regular key refresh
    cycles

-   Connection strings use the DefaultEndpointsProtocol=https format,
    enforcing encrypted transport

-   Both key1 and key2 are available to allow zero-downtime key rotation

## 8.2 Storage Security Settings

  --------------------- -------------------------------------------------
  **Secure Transfer     Enabled --- all REST API calls require HTTPS
  (HTTPS)**             

  **Storage Account Key Enabled for application authentication
  Access**              

  **Minimum TLS         1.2 --- outdated protocols rejected
  Version**             

  **Infrastructure      Disabled (standard encryption at rest active)
  Encryption**          

  **Blob Anonymous      Disabled --- no public blob access allowed
  Access**              

  **Container Access    Private on all containers
  Level**               

  **Public Network      Enabled (can be restricted per IP as needed)
  Access**              
  --------------------- -------------------------------------------------

## 8.3 Role-Based Access Control (RBAC)

Access Control (IAM) panels are available on both the Storage Account
and individual containers, enabling fine-grained RBAC assignments.
Microsoft Entra ID (formerly Azure AD) authentication is available as an
alternative to access key authentication for enhanced security via the
\"Switch to Microsoft Entra user account\" option visible in the storage
browser.

# 9. Monitoring and Performance

Azure Monitor integration was utilized to track the performance of both
the App Service Plan and the Web Application throughout development and
deployment.

## 9.1 App Service Plan Metrics

The App Service Plan \"shahid\" (B1 tier) provides built-in metrics
monitoring. The following performance data was observed during testing:

  --------------------- -------------------------------------------------
  **CPU Percentage**    \~19.86% (peak during deployment activity)

  **Memory Percentage** \~66.5% (typical for Python/Flask runtime)

  **Data In**           0 B (captured during idle monitoring window)

  **Data Out**          Monitored via Azure portal metrics charts

  **Monitoring Window** UTC-03:00 time zone, 8:00 AM session
  --------------------- -------------------------------------------------

The CPU spike visible in the monitoring chart corresponds to the
deployment and startup of the Flask application. Memory usage at \~66.5%
is within the expected range for a Python web application on the B1 tier
(1.75 GB RAM).

## 9.2 Storage Analytics

The storage account includes built-in monitoring under the Monitoring
section in the Azure portal. Blob soft delete (7 days) and container
soft delete (7 days) are enabled, providing data recovery capabilities
and aiding in auditing and compliance.

# 10. Testing and Validation

## 10.1 Local Testing

The Flask application was validated locally before Azure deployment. The
test at http://127.0.0.1:8080 confirmed:

-   Flask template rendering worked correctly (green \"FLASK TEMPLATE IS
    WORKING\" heading displayed)

-   File upload UI (Choose File + Upload button) was functional

-   Application served correctly on port 8080

## 10.2 Blob Storage Upload Testing

End-to-end upload testing was performed by uploading files through the
Flask application. The successful upload of files to the \"useruploads\"
container was verified directly in the Azure portal:

-   Initial upload: 3 files (guide, manual, projectinfo) --- all
    confirmed as Block Blobs in Hot tier

-   Subsequent upload: index.html --- confirmed present in container
    (total 4 blobs)

-   All blobs authenticated via Access Key with Lease State: Available

![](media/image12.png)

## 10.3 Azure App Service Deployment

The web application was deployed to Azure App Service. The 403 \"Web app
is stopped\" page encountered during the deployment is an expected Azure
behavior when the app service is being configured or has not yet
received its first successful startup --- not an application code error.

## 10.4 Azure Files Upload Testing

Three configuration files were uploaded to the \"sharedfiles\" Azure
Files share via the Azure portal Upload interface. All three uploads
completed successfully (100% transfer confirmed in the upload progress
panel).

![](media/image13.png)

# 11. Architecture Summary

The following diagram describes the logical architecture of the deployed
solution:

**Azure Architecture Flow:**

+-----------------------+-----------------------+-----------------------+
| **User / Browser**    | **Azure App Service** | **Azure Storage       |
|                       |                       | Account**             |
+-----------------------+-----------------------+-----------------------+
| Accesses Flask app    | Python Flask (Python  | Blob Storage:         |
| via Azure domain      | 3.12)                 | useruploads           |
|                       |                       |                       |
|                       | Linux B1 Plan         | Blob Storage: \$logs  |
|                       |                       |                       |
|                       | project3-fileapp      | Files: sharedfiles    |
+-----------------------+-----------------------+-----------------------+

The user interacts with the Flask web app hosted on Azure App Service.
The app uses the Azure Storage SDK (azure-storage-blob) with the storage
account connection string to read from and write to Blob Storage. Azure
Files is mounted or accessed via SMB for shared configuration. All data
in transit is encrypted via HTTPS (TLS 1.2+), and all data at rest is
encrypted by Azure Storage Service Encryption.

# 12. Conclusion

This project successfully demonstrated the deployment of a Python Flask
web application on Azure App Service integrated with Azure Storage
services. Key accomplishments include:

-   Provisioned a complete Azure App Service environment (plan + web
    app) on a B1 Linux tier in Canada Central

-   Configured a StorageV2 Azure Storage account with both Blob Storage
    containers and Azure Files shares

-   Implemented private access controls with TLS 1.2 enforcement and
    secure HTTPS-only transfer

-   Deployed and tested a Flask application with file upload
    functionality connected to Azure Blob Storage

-   Uploaded and verified files in both the Blob Storage \"useruploads\"
    container and the Azure Files \"sharedfiles\" share

-   Utilized Azure Monitor to track CPU, memory, and network metrics of
    the App Service Plan

-   Demonstrated the storage account Access Keys configuration for
    secure application authentication

The project establishes a solid foundation for a production-ready web
application leveraging Azure\'s PaaS (Platform as a Service)
capabilities, with clear pathways to enhance security further using
Azure AD authentication, Private Endpoints, and Managed Identities.

*End of Documentation*


---

*This repository documents a hands-on lab project completed as part of independent DevOps/cloud study. Screenshots in `/media` were captured directly during the walkthrough. Sensitive values (keys, subscription IDs) have been redacted or omitted where applicable.*

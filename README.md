# Enterprise Landing Zone (Terraform)

[![Terraform](https://img.shields.io/badge/Terraform-1.9%2B-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)](https://www.terraform.io/)
[![Azure](https://img.shields.io/badge/Microsoft_Azure-Landing_Zone-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://azure.microsoft.com/)

Reusable Terraform modules for deploying an **Azure Enterprise Landing Zone** (`dev` environment).

```mermaid
graph TD
    MG["Root Management Group"] --> DEV["Dev Environment (VNet + Key Vault + Storage)"]
```

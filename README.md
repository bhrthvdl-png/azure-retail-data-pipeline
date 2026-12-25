# Azure Retail Data Pipeline

A hands-on Azure data engineering project using UK retail sales data.

## Architecture

CSV file -> Azure Blob Storage (raw-data) -> Azure Data Factory -> Azure Blob Storage (processed-data)

## Azure Services Used
- Resource Group
- Azure Blob Storage
- Azure Data Factory

## What I Did
- Created a Resource Group in UK South.
- Created a Storage Account with locally-redundant storage.
- Created private raw-data and processed-data containers.
- Uploaded a retail sales CSV containing 17,943 transaction rows to raw-data.
- Created Azure Data Factory.
- Built and ran the Copy_Retail_Data pipeline using the Copy Data tool.
- Verified the pipeline succeeded in Monitor and the output file appeared in processed-data.

## Skills Practised
- Azure portal navigation
- Blob containers
- Linked services and datasets
- Copy activity
- Pipeline monitoring

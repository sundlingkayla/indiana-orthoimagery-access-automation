# indiana-orthoimagery-access-automation
Developed an ArcGIS ModelBuilder workflow that automated the creation of county-level imagery catalogs for all 92 Indiana counties. Performed QA/QC on orthoimagery and LiDAR datasets, managed AWS-based file references, and generated CSV inventories containing TIFF, SID, and ECW imagery URLs for streamlined user access.

## Overview

This project streamlined statewide orthoimagery data access for Indiana counties by automating county-level URL catalog generation within ArcGIS Pro. 

The workflow automated the organization of imagery references stored within AWS Cloud infrastructure and generated searchable CSV outputs for all 92 Indiana counties. 

## Problem

Users needed a faster method to locate orthoimagery files associated with their county of interest. 

Imagery datasets are being moved and stored in AWS cloud infrastructure and included in multiple formats such as:
 - TIFF
 - MrSID
 - ECW

## My Responsibilities
- Perform QA/QC on statewide orthoimagery datasets and LiDAR-derived deliverables
- Verify imagery organization and metadata integrity
- Update geodatabase attribute tables containing imagery access information
- Create an ArcGIS Pro Model Builder workflow to automate data processing
- Generate county-specific CSV outputs for all 92 counties
- Validate URL assignments and imagery file categorization
- Develop batch file for easy downloadability for all users

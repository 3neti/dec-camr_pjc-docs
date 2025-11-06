# CAMR PJC Documentation

MkDocs-based documentation for the Centralized Automated Meter Reading (CAMR) system used by PJC properties.

## Purpose

This documentation was created as part of a **turnover process** to help new development teams understand, maintain, and enhance the Laravel 8-based CAMR application located at:

```
~/Documents/DEC/camr_pjc-main/camr_pjc-main/
```

## Quick Start

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

2. **Run development server:**
   ```bash
   mkdocs serve
   ```

3. **View documentation:**
   Open http://localhost:8000 in your browser

## What's Included

### Documentation Structure
The documentation is organized into the following sections:

1. **Getting Started** - Installation, requirements, and setup
2. **System Architecture** - Technical design and data flow
3. **Core Modules** - Site, Gateway, Meter, Building, Location management
4. **Reporting** - SAP, RAW, Site, Consumption, Demand, Offline, and Site As-Built reports
5. **User Management** - Authentication and access control
6. **Database** - Schema and models
7. **API Reference** - Gateway device and load profile APIs
8. **Configuration** - Environment setup and customization
9. **Web Interface** - Web page settings and custom branding
10. **Maintenance** - Troubleshooting and known issues
11. **Appendices** - Glossary and developer notes

## Technology Stack

- **MkDocs** with Material theme
- **Mermaid** for diagrams
- **Python 3.11+**

## Building the Docs

```bash
# Build static site
mkdocs build

# Build with strict link checking
mkdocs build --strict
```

Output will be in the `site/` directory.

## Source Code Analysis

The CAMR Laravel application has the following structure:

### Key Controllers
- `CAMRSiteController` - Site management
- `CAMRGatewayController` - Gateway operations
- `CAMRMeterController` - Meter management
- `CAMRBuildingController` - Building management
- `CAMRMeterLocationController` - Location management
- `CAMRGatewayDeviceController` - Device API endpoints
- `SAPReportController` - SAP report generation
- `RAWReportController` - RAW report generation
- `SiteReportController` - Site report generation
- `ConsumptionReportController` - Consumption analysis
- `DemandReportController` - Demand analysis
- `OfflineReportController` - Offline meter reports
- `SiteAsBuiltController` - Site infrastructure documentation
- `CAMRWebpageController` - Web interface settings
- `UserController` - User management
- `UserSiteAccessController` - Site access control

### Key Models
- `SiteModel` - Sites
- `GatewayModel` - Gateways/RTUs
- `MeterModel` - Meters
- `BuildingModel` - Buildings
- `MeterLocationModel` - Meter locations
- `MeterDataModel` - Time-series data
- `CompanyModel` / `DivisionModel` - Organizational hierarchy
- `User` / `UserAccountModel` - User management
- `UserSiteAccessModel` - Site access permissions
- `WebPageSettingsModel` - Web interface customization
- `ConfigurationFileModel` - Configuration file management

### Database
- 17 migration files defining schema
- Relationships: Sites → Gateways → Meters, with Building and Location hierarchies

## Contributing

When adding documentation:

1. Create markdown files in appropriate `docs/` subdirectories
2. Update `mkdocs.yml` navigation
3. Test locally with `mkdocs serve`
4. Follow the conventions in `WARP.md`

## Support

For questions about the CAMR system or this documentation, refer to:
- The documentation itself (once complete)
- Laravel codebase at `~/Documents/DEC/camr_pjc-main/camr_pjc-main/`
- `WARP.md` for AI-assisted documentation guidance

---

**Developed by:** DEC Corporation  
**Documentation Version:** 1.0  
**Last Updated:** November 2024

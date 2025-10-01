# Silverpeak ZTC Generator

A Python-based tool for generating EdgeConnect Zero Touch Configuration (ZTC) files using templates and CSV input.

## Overview
This tool takes a Jinja2 template and CSV input file to generate EdgeConnect ZTC YAML configurations.

## Prerequisites

### Windows Setup
1. **Visual Studio Code**
   ```powershell
   winget install Microsoft.VisualStudioCode
   ```

2. **Python 3.x**
   - Download from [Python.org](https://www.python.org/downloads/)
   - ⚠️ **Important**: Check "Add Python to PATH" during installation
   - Verify installation:
     ```powershell
     python --version
     ```

3. **Required Python Packages**
   ```powershell
   pip install jinja2 "ruamel.yaml"
   ```

## Quick Start

1. **Clone the Repository**
   ```powershell
   git clone https://github.com/yourusername/silverpeak-ztc-generator.git
   cd silverpeak-ztc-generator
   ```

2. **Prepare Your CSV File**
   Create `ztc_variables.csv` with your site details:
   ```csv
   hostname,site,address,address2,city,state,zipCode,country,lanInterfaceComment,lanIpAddressMask,wan0InterfaceComment,wan0IpAddressMask,wan0NextHop,wan0OutboundMaxBandwidth,wan0InboundMaxBandwidth,wan1InterfaceComment,wan1IpAddressMask,wan1NextHop,wan1OutboundMaxBandwidth,wan1InboundMaxBandwidth,bandwidthLevel
   LONAEC01,London,123 Main St,,London,Greater London,SW1A 1AA,UK,LAN Interface,192.168.1.1/24,WAN0 Interface,10.0.0.1/30,10.0.0.2,500000,500000,WAN1 Interface,10.0.0.5/30,10.0.0.6,500000,500000,base
   ```

3. **Generate ZTC Files**
   ```powershell
   python ztc_generator.py ec10104-tier2.j2 ztc_variables.csv
   ```

   With custom output directory:
   ```powershell
   python ztc_generator.py ec10104-tier2.j2 ztc_variables.csv --output custom_output
   ```

## File Structure
```
silverpeak-ztc-generator/
├── ec10104-tier2.j2          # Jinja2 template
├── ztc_generator.py          # Python script
├── ztc_variables.csv         # CSV input file
├── README.md                 # This file
└── output/                   # Generated configurations
```

## Usage Details

### Command Line Arguments
- `template`: Path to Jinja2 template file (required)
- `csv`: Path to CSV input file (required)
- `--output` or `-o`: Output directory (optional, defaults to 'output')

### Output Files
- Generated in the `output` directory (or specified custom directory)
- Named format: `hostname-ztc-YYYY-MM-DD.yml`
- Preserves all comments and formatting from template

## Troubleshooting

### Common Issues

1. **"Python not found"**
   - Reinstall Python, ensuring "Add Python to PATH" is checked
   - Restart PowerShell

2. **"Module not found"**
   ```powershell
   pip install jinja2 "ruamel.yaml"
   ```

3. **Permission Errors**
   - Run PowerShell as Administrator

## License
MIT License

## Author
Owen Parsons

---
For more information or support, please open an issue on

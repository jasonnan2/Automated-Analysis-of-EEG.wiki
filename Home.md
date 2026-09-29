# Automated-Analysis-of-EEG

This package automatically analyzes complex ERP and source localized EEG experiment structures off minimally processed time series data. Integration after epoching with [EEGLAB](https://sccn.ucsd.edu/eeglab/). Source localized EEG is calculated with [dsi](https://github.com/aojeda/dsi/). 

# Two scripts to do it all 

## [Scalp Based Analysis](https://github.com/jasonnan2/Automated-Analysis-of-EEG/wiki/3.-%F0%9F%A7%A0-Scalp%E2%80%90Based-EEG-Function-Reference) with [runElectrode.m](https://github.com/jasonnan2/Automated-Analysis-of-EEG/blob/main/scripts/main/runElectrode.m)

<table>
  <tr>
    <th colspan="2" style="text-align:center">Scalp Topoplot</th>
  </tr>
  <tr>
    <td colspan="2" style="text-align:center">
      <img src="https://raw.githubusercontent.com/jasonnan2/Automated-Analysis-of-EEG/main/samplePlots/scalpTopo.jpg" alt="Scalp Topoplot" width="607" height="160">
    </td>
  </tr>
  <tr>
    <th>Overlaid ERP</th>
    <th>Grouped Bar Plots</th>
  </tr>
  <tr>
    <td>
      <img src="https://raw.githubusercontent.com/jasonnan2/Automated-Analysis-of-EEG/main/samplePlots/scalpERP.jpg" alt="ERP" width="298" height="231">
    </td>
    <td>
      <img src="https://raw.githubusercontent.com/jasonnan2/Automated-Analysis-of-EEG/main/samplePlots/scalpBar.jpg" alt="Bar Plot" width="298" height="231">
    </td>
  </tr>
</table>


## [Source Localized Analysis](https://github.com/jasonnan2/Automated-Analysis-of-EEG/wiki/4.-%F0%9F%A7%A0-Source%E2%80%90Based-Analysis-Reference) with [runSource.m](https://github.com/jasonnan2/Automated-Analysis-of-EEG/blob/main/scripts/main/runSource.m)

<table>
  <tr>
    <th style="text-align:center;">Brain Map</th>
    <th style="text-align:center;">Network Differences</th>
  </tr>
  <tr>
    <td rowspan="3" style="text-align:center;">
      <img src="https://github.com/jasonnan2/Automated-Analysis-of-EEG/blob/main/samplePlots/roiBrainMap.jpg" alt="Alt Text" width="481.8 " height="616 ">
    </td>
    <td style="text-align:center;">
      <img src="https://github.com/jasonnan2/Automated-Analysis-of-EEG/blob/main/samplePlots/networkDifferences.jpg" alt="Alt Text" width="485.6" height="284 ">
    </td>
  </tr>
  <tr>
    <th style="text-align:center;">Network Connectivity</th>
  </tr>
  <tr>
    <td style="text-align:center;">
      <img src="https://github.com/jasonnan2/Automated-Analysis-of-EEG/blob/main/samplePlots/networkConnectivity.jpg" alt="Alt Text" width=" 485.6" height="320 ">
    </td>
  </tr>
</table>

# Install 

1. [Download](https://github.com/jasonnan2/Automated-Analysis-of-EEG/archive/refs/heads/main.zip)
2. Uncompress
3. Place in active MATLAB directory or add to MATLAB path. 
4. Follow the template in [makeSampleData.m](https://github.com/jasonnan2/Automated-Analysis-of-EEG/blob/main/scripts/main/makeSampleData.m) to format data. [Sample Data](https://github.com/jasonnan2/Automated-Analysis-of-EEG/blob/main/samplePlots/sample.mat) is also provided.
5. Follow [runERP.m](https://github.com/jasonnan2/Automated-Analysis-of-EEG/blob/main/scripts/main/runERP.m) for scalp EEG pipeline. 
6. Follow [runERSP.m](https://github.com/jasonnan2/Automated-Analysis-of-EEG/blob/main/scripts/main/runERSP.m) to generate ERSP plots. 
7. Follow [runSource.m](https://github.com/jasonnan2/Automated-Analysis-of-EEG/blob/main/scripts/main/runSource.m) for source localized EEG pipeline. 

# [Formatting Input Object and Analysis Parameters](https://github.com/jasonnan2/Automated-Analysis-of-EEG/wiki/1.-Formatting-Input-Object-and-Analysis-Parameters)

Your input should follow a specific structure using a MATLAB struct called project. Below is a guide to each required field and how to populate it. [Sample Script](https://github.com/jasonnan2/Automated-Analysis-of-EEG/blob/main/scripts/main/makeSampleData.m)

* [Example](https://github.com/jasonnan2/Automated-Analysis-of-EEG/wiki/1.-Formatting-Input-Object-and-Analysis-Parameters#example)

* [Project Metadata](https://github.com/jasonnan2/Automated-Analysis-of-EEG/wiki/1.-Formatting-Input-Object-and-Analysis-Parameters#project-metadata)

* [Formatting EEG Data](https://github.com/jasonnan2/Automated-Analysis-of-EEG/wiki/1.-Formatting-Input-Object-and-Analysis-Parameters#formatting-eeg-data)

# [Analysis Configuration: Required and Optional Definitions](https://github.com/jasonnan2/Automated-Analysis-of-EEG/wiki/2.-Analysis-Configuration:-Required-and-Optional-Definitions)

To run an analysis, you must define a few required parameters, including time windows of interest (timeRange) and the baseline period (baselineTime). Additional optional settings can be customized through the cfg struct to control how the analyses are run and plotted.

* [Example: Defining Required Fields](https://github.com/jasonnan2/Automated-Analysis-of-EEG/wiki/2.-Analysis-Configuration:-Required-and-Optional-Definitions#example-defining-required-fields)

* [Example: Optional Config Definition](https://github.com/jasonnan2/Automated-Analysis-of-EEG/wiki/2.-Analysis-Configuration:-Required-and-Optional-Definitions#example-optional-config-definition)

* [Required Parameters Reference](https://github.com/jasonnan2/Automated-Analysis-of-EEG/wiki/2.-Analysis-Configuration:-Required-and-Optional-Definitions#required-parameters)

* [Configuring Analysis (cfg Struct) Reference](https://github.com/jasonnan2/Automated-Analysis-of-EEG/wiki/2.-Analysis-Configuration:-Required-and-Optional-Definitions#configuring-analysis-cfg-struct)

# [🧠 Scalp‐Based EEG Function Reference](https://github.com/jasonnan2/Automated-Analysis-of-EEG/wiki/3.-%F0%9F%A7%A0-Scalp%E2%80%90Based-EEG-Function-Reference)

This page outlines the standard analysis workflow using the ScalpObject class to process, analyze, and visualize scalp-level EEG data. Reference script is [runERP.m](https://github.com/jasonnan2/Automated-Analysis-of-EEG/blob/main/scripts/main/runERP.m).

* [Example](https://github.com/jasonnan2/Automated-Analysis-of-EEG/wiki/3.-%F0%9F%A7%A0-Scalp%E2%80%90Based-EEG-Function-Reference#example)

* [📚 Initial Set Up and Processing](https://github.com/jasonnan2/Automated-Analysis-of-EEG/wiki/3.-%F0%9F%A7%A0-Scalp%E2%80%90Based-EEG-Function-Reference#-initial-set-up-and-processing)

* [Main Analysis Functions](https://github.com/jasonnan2/Automated-Analysis-of-EEG/wiki/3.-%F0%9F%A7%A0-Scalp%E2%80%90Based-EEG-Function-Reference#main-analysis-functions)

# [Source‐Based Analysis Reference](https://github.com/jasonnan2/Automated-Analysis-of-EEG/wiki/4.-%F0%9F%A7%A0-Source%E2%80%90Based-Analysis-Reference)

This section outlines the standard analysis workflow using the SourceObject class to process, analyze, and visualize source localized EEG data. Reference script is [runSource.m](https://github.com/jasonnan2/Automated-Analysis-of-EEG/blob/main/scripts/main/runSource.m)
* [Example](https://github.com/jasonnan2/Automated-Analysis-of-EEG/wiki/4.-%F0%9F%A7%A0-Source%E2%80%90Based-Analysis-Reference#example)

* [📚 Initial Set Up and Processing](https://github.com/jasonnan2/Automated-Analysis-of-EEG/wiki/4.-%F0%9F%A7%A0-Source%E2%80%90Based-Analysis-Reference#-initial-set-up-and-processing)

* [Main Analysis Section](https://github.com/jasonnan2/Automated-Analysis-of-EEG/wiki/4.-%F0%9F%A7%A0-Source%E2%80%90Based-Analysis-Reference#main-analysis-section)

# [Extra Functionality and Examples](https://github.com/jasonnan2/Automated-Analysis-of-EEG/wiki/6.-Extra-Functionality-and-Examples)

* [Apply Custom Function to Time-Series Data](https://github.com/jasonnan2/Automated-Analysis-of-EEG/wiki/6.-Extra-Functionality-and-Examples#apply-custom-function-to-time-series-data)

* [More functionality for neural behavioral models](https://github.com/jasonnan2/Automated-Analysis-of-EEG/wiki/6.-Extra-Functionality-and-Examples#more-functionality-for-neural-behavioral-models)

# Package Structure

📁[/samplePlots](https://github.com/jasonnan2/Automated-Analysis-of-EEG/tree/main/samplePlots) - Sample data and plots generated with this package. Output of [runERP.m](https://github.com/jasonnan2/Automated-Analysis-of-EEG/blob/main/scripts/runERP.m) and [runSource.m](https://github.com/jasonnan2/Automated-Analysis-of-EEG/blob/main/scripts/runSource.m)

📂[/scripts](https://github.com/jasonnan2/Automated-Analysis-of-EEG/tree/main/scripts) - Contains all the code

* 📁[DataAnalysis/](https://github.com/jasonnan2/Automated-Analysis-of-EEG/tree/main/scripts/DataAnalysis) - Contains class object code and dependent functions. 

* 📁[main/](https://github.com/jasonnan2/Automated-Analysis-of-EEG/tree/main/scripts/main) - Contains scripts to run different analysis. 

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](./LICENSE) file for details.

## 📖 Citation

If you use this work, please cite:

> Nan, J., et al. (2025). *Climate trauma from wildfire exposure impacts cognitive decision-making*. Nature Scientific Reports.  
> [https://doi.org/10.1038/s41598-025-94672-0](https://doi.org/10.1038/s41598-025-94672-0)

<details>
<summary>BibTeX</summary>

```bibtex
@article{nan2025,
  author    = {Nan, Jason et. al},
  title     = {Climate trauma from wildfire exposure impacts cognitive decision-making},
  journal   = {Nature Scientific Reports},
  year      = {2025},
  volume    = {},
  number    = {},
  pages     = {},
  doi       = {10.1038/s41598-025-94672-0}
}




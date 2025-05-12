# Automated-Analysis-of-EEG

This package automatically analyzes complex ERP and source localized EEG experiment structures after preprocessing with [EEGLAB](https://sccn.ucsd.edu/eeglab/). Source localized EEG is calculated with [dsi](https://github.com/aojeda/dsi/). 

# Install 

1. [Download](https://github.com/jasonnan2/Automated-Analysis-of-EEG/archive/refs/heads/main.zip)
2. Uncompress
3. Place in active MATLAB directory or add to MATLAB path. 
4. Follow the template in [makeSampleData.m](https://github.com/jasonnan2/Automated-Analysis-of-EEG/blob/main/scripts/main/makeSampleData.m) to format data. [Sample Data](https://github.com/jasonnan2/Automated-Analysis-of-EEG/blob/main/samplePlots/sample.mat) is also provided.
5. Follow [runERP.m](https://github.com/jasonnan2/Automated-Analysis-of-EEG/blob/main/scripts/main/runERP.m) for scalp EEG pipeline. 
6. Follow [runERSP.m](https://github.com/jasonnan2/Automated-Analysis-of-EEG/blob/main/scripts/main/runERSP.m) to generate ERSP plots. 
7. Follow [runSource.m](https://github.com/jasonnan2/Automated-Analysis-of-EEG/blob/main/scripts/main/runSource.m) for source localized EEG pipeline. 

# Formatting Input Object and Analysis Parameters

* [Formatting Project metadata](https://github.com/jasonnan2/Automated-Analysis-of-EEG/wiki/2.-Formatting-Input-Object-and-Analysis-Parameters#formatting-project-metadata)

* [Formatting EEG Data](https://github.com/jasonnan2/Automated-Analysis-of-EEG/wiki/2.-Formatting-Input-Object-and-Analysis-Parameters#formatting-eeg-data)

* [Example](https://github.com/jasonnan2/Automated-Analysis-of-EEG/wiki/2.-Formatting-Input-Object-and-Analysis-Parameters#example)

# User Defined Analysis Parameters

* [🛠️ Analysis Configuration: Required and Optional Definitions](https://github.com/jasonnan2/Automated-Analysis-of-EEG/wiki/3.-User-Defined-Analysis-Parameters#%EF%B8%8F-analysis-configuration-required-and-optional-definitions)

* [Configuring Analysis (cfg Struct)](https://github.com/jasonnan2/Automated-Analysis-of-EEG/wiki/3.-User-Defined-Analysis-Parameters#configuring-analysis-cfg-struct)

# Scalp Analysis


# Source Analysis


# Package Structure

📁[/samplePlots](https://github.com/jasonnan2/Automated-Analysis-of-EEG/tree/main/samplePlots) - Sample data and plots generated with this package. Output of [runERSP.m](https://github.com/jasonnan2/Automated-Analysis-of-EEG/blob/main/scripts/runERSP.m) and [runSource.m](https://github.com/jasonnan2/Automated-Analysis-of-EEG/blob/main/scripts/runSource.m)

📂[/scripts](https://github.com/jasonnan2/Automated-Analysis-of-EEG/tree/main/scripts) - Contains all the code

* 📁[DataAnalysis/](https://github.com/jasonnan2/Automated-Analysis-of-EEG/tree/main/scripts/DataAnalysis) - Contains class object code and dependent functions. 

* 📁[main/](https://github.com/jasonnan2/Automated-Analysis-of-EEG/tree/main/scripts/main) - Contains scripts to run different analysis. 

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](./LICENSE) file for details.

## 📖 Citation

If you use this work, please cite:

> Nan, J., et al. (2025). *Climate trauma from wildfire exposure impacts cognitive decision-making*. Scientific Reports.  
> [https://doi.org/10.1038/s41598-025-94672-0](https://doi.org/10.1038/s41598-025-94672-0)

<details>
<summary>BibTeX</summary>

```bibtex
@article{nan2025,
  author    = {Nan, Jason and others},
  title     = {Title of the paper},
  journal   = {Scientific Reports},
  year      = {2025},
  volume    = {},
  number    = {},
  pages     = {},
  doi       = {10.1038/s41598-025-94672-0}
}




Open the popHeath.yml located in the popHealth/config subdirectory.

**For the EH programs, make the following edits:**

```
qrda_cms_program: EH_PROGRAM
:information_recipient:
    :identifier:
      :root:
      :extension: "HQR_EHR_IQR"
```

Note that the value for the :extension depends on the CMS Program, use the following value for the specific program
* Hospital Quality Reporting for the EHR Incentive Program use: HQR_EHR
* Hospital Quality Reporting for the EHR Incentive Program and the IQR Program use: HQR_EHR_IQR
* Hospital Quality Reporting for the Inpatient Quality Reporting Program use: HQR_IQR
* Hospital Quality Reporting for Inpatient Quality Reporting Program voluntary submissions use: HQR_IQR_VOL
* Hospital Quality Reporting for Episode Payment Model voluntary submissions: HQR_EPM_VOL

**For the EP programs, make the following edits:**

MIPS and MIPS Individual programs, set
```
qrda_cms_program: MIPS
```
CPC+ program, set
```
qrda_cms_program: CPCPLUS
``` 
After saving the edit, restart the Apache2 web server to enable the setting
```
sudo service apache2 restart
```


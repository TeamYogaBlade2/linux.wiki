## `include/dt-bindings/reset/mt6589-resets.h`

### `MT6589_PERI_PWRAP_BRIDGE_SW_RST`

https://github.com/bq/aquaris-5/blob/bc1d0d0e35c969670e2d869001be944ad0c9c5e5/mediatek/platform/mt6589/kernel/drivers/pmic_wrap/pwrap_hal.c#L855-L868

### wdt reset

```
/*WDT_SWSYSRST*/
#define MTK_WDT_SWSYS_RST_PWRAP_SPI_CTL_RST	(0x0800)
#define MTK_WDT_SWSYS_RST_APMIXED_RST	(0x0400)
#define MTK_WDT_SWSYS_RST_MD_LITE_RST	(0x0200)
#define MTK_WDT_SWSYS_RST_INFRA_AO_RST	(0x0100)
#define MTK_WDT_SWSYS_RST_MD_RST	(0x0080)
#define MTK_WDT_SWSYS_RST_DDRPHY_RST	(0x0040)
#define MTK_WDT_SWSYS_RST_IMG_RST	(0x0020)
#define MTK_WDT_SWSYS_RST_VDEC_RST	(0x0010)
#define MTK_WDT_SWSYS_RST_VENC_RST	(0x0008)
#define MTK_WDT_SWSYS_RST_MFG_RST	(0x0004)
#define MTK_WDT_SWSYS_RST_DISP_RST	(0x0002)
#define MTK_WDT_SWSYS_RST_INFRA_RST	(0x0001)
```
https://github.com/bq/aquaris-5/blob/bc1d0d0e35c969670e2d869001be944ad0c9c5e5/mediatek/platform/mt6589/kernel/core/include/mach/mt_wdt.h#L56-L68
https://matrix.to/#/!HYhQKvbCtjMyVNDifY:nope.chat/$znomAfOCk9ZxvpVxXcASv9lKOl6thaUm3fAoH4sowT0?via=unredacted.org&via=matrix.org&via=nope.chat

## PMIC

### VBAT_CV_VTH

```c
extern int g_pmic_cid;

void upmu_set_rg_vbat_cv_vth(U32 val)
{
  U32 ret=0;

  pmic_lock();

  if(g_pmic_cid == 0x1020)
  {
    if( (val==0x01) || (val==0x02) || (val==0x03) || (val==0x04) ||
        (val==0x05) || (val==0x06) || (val==0x07) || (val==0x08) ||
        (val==0x09) || (val==0x0A) || (val==0x0B) || (val==0x0C) 
        )
    {
        printk("[upmu_set_rg_vbat_cv_vth] cannot set %d in 0x1020, need reset to 0x0 \n", val);
        val=0x0; // reset to 4.2V        
    }
  }
  
  ret=pmic_config_interface( (U32)(CHR_CON3),
                             (U32)(val),
                             (U32)(PMIC_RG_VBAT_CV_VTH_MASK),
                             (U32)(PMIC_RG_VBAT_CV_VTH_SHIFT)
	                         );
  pmic_unlock();
}
```
https://github.com/bq/aquaris-5/blob/bc1d0d0e35c969670e2d869001be944ad0c9c5e5/mediatek/platform/mt6589/kernel/drivers/power/upmu_common.c#L251-L277

(akku's PMIC CID: 2020)

### vrf18_2 mode name

```
    if (( g_pmic_cid != 0) && (get_gpu_power_src()==0) && (subsys_is_on(SYS_MFG)==0))
    {
        upmu_set_rg_vrf18_2_modeset(0); // PFM mode
    }


    if(( g_pmic_cid != 0) && (get_gpu_power_src()==0))
    {
        upmu_set_rg_vrf18_2_modeset(1); // force PWM mode
    }
```

https://github.com/bq/aquaris-5/blob/bc1d0d0e35c969670e2d869001be944ad0c9c5e5/mediatek/platform/mt6589/kernel/drivers/gpu/pvr/services4/system/mt6589/sysutils_linux.c
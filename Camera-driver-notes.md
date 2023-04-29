Extracted from a machine-translated copy of Rockchip_Driver_Guide_VI_CN_v1.1.1.pdf


# RK3588 features
* One VICAP
* MIPI dphy configured as either 4 2-lane interfaces or 2 4-lane interfaces, 2.5Gbps/lane
* MIPI dcphy configured as either 4 2-lane dphy or 2 3-lan cphy interfaces, 2.5Gbps/lane
* DVP: BT610/BT656/BT1120 pclk 150MHz
* 4672x3504 single ISP, 8192x6144 dual ISP synthesis
* Up to 3 frames of HDR

# RK3588S features
* One VICAP
* MIPI dphy configured as either 2 2-lane interfaces or 1 4-lane interface, 2.5Gbps/lane
* MIPI dcphy configured as either 2 4-lane dphy or 2 3-lan cphy interfaces, 2.5Gbps/lane
* DVP: BT610/BT656/BT1120 pclk 150MHz
* 4672x3504 single ISP, 8192x6144 dual ISP synthesis
* Up to 3 frames of HDR

# RKISP driver framework
![rkisp-driver-framework](https://user-images.githubusercontent.com/3137284/235303023-4ec547ee-ae6c-44d7-9a8c-126e02451115.jpg)

| Name | Type | Description |
|------|------|-------------|
| rkisp_mainpath | v4l2_vdevcapture | YUV or RAW format, supports cropping |
| rkisp_selfpath | v4l2_vdevcapture | YUV or RGB format, supports cropping |
| rkisp-isp-subdev | v4l2_subdev | Internal ISP blocks.  Format/size on sink pad match sensor format/size.  Format on source pad should be RAW if vdev output format is RAW, otherwise YUYV2X8.  Source pad size should be <= sink pad size. |
| rkisp-mip-front | v4l2_vdevcpature | Provides raw image luma |
| rkisp-statistics | v4l2_vdevcapture | Provides image color statistics |
| rkisp-input-params | v4l2_vdevoutput | Accepts parameters for AWB and other image enhancement blocks |
| rkisp_rawrd0_m | v4l2_vdevoutput | Raw image read from DDR to ISP, used for HDR middle frame |
| rkisp_rawrd1_l | v4l2_vdevoutput | Raw image read from DDR to ISP, used for HDR long frame |
| rkisp_rawrd2_s | v4l2_vdevoutput | Raw image read from DDR to ISP, used for HDR short frame |
| rkisp-csi-subdev | v4l2_subdev | MIPI-CSI configuration |
| rkisp_rawwr0 | v4l2_vdevcapture | Raw image write from sensor to DDR, used for HDR middle frame |
| rkisp_rawwr1 | v4l2_vdevcapture | Raw image write from sensor to DDR, used for HDR long frame |
| rkisp_rawwr2 | v4l2_vdevcapture | Raw image write from sensor to DDR, used for HDR short frame |
| rkisp_rawwr3 | v4l2_vdevcapture | Raw image write from sensor to DDR |
| rockchip-mipi-dphy-rx | v4l2_subdev | MIPI-DPHY configuration |
| rkisp-bridge-ispp | v4l2_subdev | ISP output to ISPP (YUV) |
| rkisp-ispp-subdev | v4l2_subdev | Format and size on sink pad == ISP output, max 4416x3312, min 66x258 |
! rkispp_m_bypass | v4l2_vdevcapture | Full resolution, YUV format |
| rkispp_scale0 | v4l2_vdevcapture | YUV format, full or scaled resolution (range 1-8 ratio).  Max width 3264 (YUV422), 2080 (YUV420) |
| rkispp_scale1 | v4l2_vdevcapture | YUV format, full or scaled resolution (range 2-8 ratio).  Max width 1280 |
| rkispp_scale2 | v4l2_vdevcapture | YUV format, full or scaled resolution (range 1-8 ratio).  Max width 1280 |

# VI path on RK3588

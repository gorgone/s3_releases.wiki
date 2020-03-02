<a name="top" />

[**HOME**](Home) » [**Documentation**](Documentation-Overview) » [**Configuration-Files**](Configuration-Files-Overview) » [**toolchain.cfg**](Configuration-File-toolchain.cfg)

### file location: `/opt/s3_releases/support/toolchains.cfg/{TOOLCHAIN_NAME}`

| Option                | Description                     | Sample                    |
|-----------------------|---------------------------------|-------------------------------|
| _toolchainname        | 			* Name of the corresponding cross toolchain in the s3's toolchain folder. The name of the cross toolchain configuration file and the cross toolchain name should match. | `_toolchainname="mipsel";` |
| _description          | 			* Cross toolchain description used in simplebuild menus. | `_description="Dreambox & VU+ (OE 1.6)";` |
| _compiler             | 				* File name of the cross toolchains gcc compiler binary file without the ending gcc. | `_compiler="mipsel-unknown-linux-gnu-";` |
| _sysroot | 				* Relative path of the cross toolchain sysroot folder. | `_sysroot="mipsel-unknown-linux-gnu/sys-root/usr";` |
| _libsearchdir<br/>(currently not used)         | 			* Additional library search directory for the gcc compiler to search for required libraries during the build process | `_libsearchdir="/lib";` |
| _stagingdir<br/>(optional)           | 				* Indicates (0\|1) whether the cross toolchain needs the additional environment variable STAGING_DIR is set when building or not. If _stagingdir="1", s3 sets the STAGING_DIR automatically during build process. | `_stagingdir="1";` |
| _self_build<br/>(optional)           | 				* Indicates (0\|1) whether the cross toolchain was created on the build computer or not. This variable is automatically set up in the toolchain configuration file, e.g. by the s3TUP plugin after creating a new cross toolchain. | |
default_use             		* Standard build configuration variables for oscam used by this cross toolchain. | |
| _oscamconfdir_custom  | 	* Custom configuration directory where oscam expects its configuration files. | |
| _oscamconfdir_default | 	* Default configuration directory where oscam expects its configuration files. | |
| _toolchainfilename    | 		* base64 encoded name of the archive containing the cross toolchain. The archive is downloaded and saved in the in the s3's downloads folder. | |
| _md5sum               | 					* MD5 sum of the cross toolchain archive downloaded and saved in the in the s3's downloads folder. | |
| _tc_info              | 				* Extended information about the cross toolchain. This info is displayed in simplebuild menus. | |
| _tc_infolines         | 			* Number of lines of the cross toolchain information in _tc_info. | |

[Back to top](#top)
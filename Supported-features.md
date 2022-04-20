The following are supported and tested in JUDI. Please report any issue or error you may encounter in the [issue](https://github.com/slimgroup/JUDI.jl/issues) page.

Nomenclature:
- ISO: Isotropic acoustic
- TTI: Transverse tilted isotropic
- VISCOAC: Visco-acoustic
- FS: Free surface
- ES: Rank 1 Extended Source `w(x)*q(t)`

|                  	| ISO                	| ISO FS 	| TTI                	| TTI FS | VISCOAC | VISCOAC FS  | ISO ES             	| ISO ES FS 	| TTI ES             	| TTI ES FS 	|  VISCOAC ES  | VISCOAC ES FS |
|------------------	|--------------------	|--------	|--------------------	|--------	|--------------------	|-----------	|--------------------	|-----------	|-----------	|-----------	|
| Linearity F      	|  :white_check_mark:              	|  :white_check_mark:  	|  :white_check_mark:              	|  :white_check_mark:  	|  :white_check_mark:              	|  :white_check_mark:     	|  :white_check_mark:              	|  :white_check_mark:     	|:white_check_mark:     	|:white_check_mark:     	|
| Linearity J      	|  :white_check_mark:              	|  :white_check_mark:  	|  :white_check_mark:              	|  :white_check_mark:  	|  :white_check_mark:              	|  :white_check_mark:     	|  :white_check_mark:              	|  :white_check_mark:     	|:white_check_mark:     	|:white_check_mark:     	|
| adjoint F        	| :white_check_mark: 	|  :white_check_mark:  	| :white_check_mark: 	|  :white_check_mark:  	| :white_check_mark: 	|  :white_check_mark:     	| :white_check_mark: 	|  :white_check_mark:     	|:white_check_mark:     	|:white_check_mark:     	|
| adjoint J        	| :white_check_mark: 	|  :white_check_mark:  	| :white_check_mark: 	|  :white_check_mark:  	| :white_check_mark: 	|  :white_check_mark:     	| :white_check_mark: 	|  :white_check_mark:     	|:white_check_mark:     	|:white_check_mark:     	|
| Jacobian test    	| :white_check_mark: 	|  :white_check_mark:  	| :white_check_mark: 	|  :white_check_mark:   	|  :white_check_mark:              	|  :white_check_mark:     	| :white_check_mark: 	|  :white_check_mark:     	|:white_check_mark:     	|:white_check_mark:     	|
| ISIC             	| :white_check_mark: 	|  :white_check_mark:  	| :white_check_mark: 	|  :white_check_mark:  	| :white_check_mark: 	|  :white_check_mark:     	|  :white_check_mark:              	|  :white_check_mark:     	|:white_check_mark:     	|:white_check_mark:     	|
| DFT              	| :white_check_mark: 	|  :white_check_mark:  	|  :white_check_mark:              	|  :white_check_mark:  	| :white_check_mark: 	|  :white_check_mark:     	|  :white_check_mark:              	|  :white_check_mark:     	|:white_check_mark:     	|:white_check_mark:     	|
| Time subsampling 	| :white_check_mark: 	|  :white_check_mark:  	| :white_check_mark: 	|  :white_check_mark:  	| :white_check_mark: 	|  :white_check_mark:     	|  :white_check_mark:              	|  :white_check_mark:     	|:white_check_mark:     	|:white_check_mark:     	|
| checkpointing    	| :white_check_mark: 	|  :white_check_mark:  	| :white_check_mark: 	|  :white_check_mark:  	| :white_check_mark: 	|  :white_check_mark:     	|  :white_check_mark:              	|  :white_check_mark:     	| :white_check_mark:     	|:white_check_mark:     	|
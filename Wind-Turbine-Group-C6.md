## API Features
This API is makes it easier to use the dsPIC33CH128MP508 in the context of the Wind Turbine Project. It features functions to program both the Master and Slave core and their individual peripherals. 

The **Master** page contains functions specific to the Master core likewise for the **Slave** page. The **Common** page contains functions that are included in both cores.

To get started, include only the API header in main. This header file contains the standard libraries as well as the header files for all functions contained in the API. 
```C
/* Master Core */
#include "master_API.h"

int main(void){
     /* Your code here */
     return 0;
}
```
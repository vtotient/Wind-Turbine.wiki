## Initialize API
### `void init_master_api(void)`
Initializes the system. Include in main. There is no need to initialize any other modules if this function is called. All modules are automatically initialized.
```
* RETURN: NULL
*
* PRE: 	  Nothing executed yet
*
* POST:	  API ready to use
```

## Stepper Motor Interface
Contains the global variable `zero` which stores the zero point of the potentiometer. Upon start up, if `init_master_api()` is called the ADC module captures and stores the current wind sensor value. This is stored in zero and is defined as the "desired position" for the stepper motor.

### `void init_stepper_interface(void)`
Initialize the stepper motor.
```
 * RETURN:  NULL
 *
 * PRE:     NULL
 *
 * POST:    Stepper motor may now be opperated on
```

### `void wind_sensor_calibrate(void)`
Set the zero point. Called by init_stepper_interface.
```
 * RETURN:  NULL
 *
 * PRE:     ADC initialized
 *
 * POST:    Stepper motor can now follow wind tracking algorithm
```

### `bool track_wind(void)`
Track wind direction and request stepper motor to follow. 
```
 * RETURN:  Bool value. False if error has occurred
 *
 * PRE:     Stepper and wind sensor initialized
 *
 * POST:    Stepper tracks wind
```

### `void spin_clockwise(void)`
Starts the stepper in a clockwise direction. The direction is encodng in the flags.step_dir field. A value of 0 corresponds to clockwise.
```
 * RETURN:  NULL
 * 
 * PRE:     Stepper is initialized. Flags are initialized. 
 * 
 * POST:    Stepper starts is a clockwise direction
```

### `void spin_counterclockwise(void)`
Starts the stepper in a counterclockwise direction. The direction is encodng in the flags.step_dir field. A value of 1 corresponds to counterclockwise.
```
 * RETURN:  NULL
 * 
 * PRE:     Stepper is initialized. Flags are initialized. 
 * 
 * POST:    Stepper starts is a counterclockwise direction
```

### `void change_stepper_dir(void)`
Changes the direction of the stepper motor. Done by swapping the dc and phase of pmw1<->pwm2 and pwm3<->pwm4.
```
 * RETURN:	NULL
 * 
 * PRE: 	Stepper initialized
 *
 * POST:	Stepper motor rotates in opposite direction
```

### `void stop_stepper(void)`
Stops stepper motor by stopping PWM
```
 * RETURN: NULL
 * 
 * PRE:     Stepper initialized
 *
 * POST:    Stepper motor stopped
```

### `void start_stepper(void)`
Starts stepper motor by starting PWM.
```
 * RETURN: NULL
 * 
 * PRE:     Stepper initialized
 *
 * POST:    Stepper motor starts
```

## Uart Module
Code is borrowed from the microchip website. To use the serial port simply perform a normal `printf` statement.
```C
printf("Its windy today");
```

## Code Examples
```C
/* Stepper starts rotating depending on flags.step_dir */
start_stepper();
stop_stepper();

spin_clockwise();
change_stepper_dir();
stop_stepper();
```
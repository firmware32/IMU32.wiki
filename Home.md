Welcome to the IMU32 wiki!

##  IMU32 - accelerometer (MPU6050), gyroscope(MPU6050) and magnetometer (HMC5883L). 
An inertial measurement unit ([IMU](https://en.wikipedia.org/wiki/Inertial_measurement_unit)) is an electronic device that measures and reports a body's specific force, angular rate, and sometimes the magnetic field surrounding the body, using a combination of accelerometers and gyroscopes, sometimes also magnetometers

![](https://raw.githubusercontent.com/firmware32/IMU32/master/docs/GY-87.jpg)

	#include "Arduino.h"
	#include <Wire.h>
	#include "MPU605032.h"
	#include "Sensor32.h"
	#include "SPI2C.h"
	#include "I2C32.h"
	SPI2C_config mpu6xxx32Config = { SPI2C_type_e::SPI2C_I2C,0x68,SPI2C_I2C_CLOCK_400, SPI2C_NOT_USED,SPI2C_NOT_USED };

	void MPU605032::init()
	{
		setConfig();
		sensor_orientation_t defOrient = { { SENSOR_X ,SENSOR_Y, SENSOR_Z,},{1,1,1} };
		AccOrientation = defOrient;
		GyroOrientation = defOrient;

		setSleepEnabled(true);
		delay(10);
		setSleepEnabled(false);
		delay(10);
		setClock(MPU6050_CLOCK_PLL_XGYRO);
		setGyroRange(MPU6050_GYRO_FS_2000);
		setAccRange(MPU6050_ACCEL_FS_2);
		setSleepEnabled(false);
		delay(10);
		setI2CBypassEnabled(true);
		setI2CMasterModeEnabled(false);
	}
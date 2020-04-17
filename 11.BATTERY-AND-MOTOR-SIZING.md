# Battery and motor sizing:
|Sl.no|Motor used|Position|
|-|-|-|
|1.|DC Motors(two)|Rolling Motion|
|2.|Servo Motor|Counting Notes|

### DC Motor:

Mass of shaft (m)= 100g = 0.1 kg

Radius of the shaft (r)= 0.4cm

Co-efficient of friction between wheels and foam sheet (μ) = 0.06

Acceleration due to gravity (g) = 9.8 m/s² = 980 cm/s²

Factor of safety (f) = 1.5

Force (F) = m * g * μ = 0.1 * 980 * 0.06 = 5.88 N

Torque = F * r * f = 5.88 * 0.4 * 1.5 = 3.53 kg-cm

Maximum current consumed by DC Motor = 300 mA

**DC Motor Rated:30 RPM AT 12V**
### Servo Motor:

Mass (m) = 20 g = 0.02 kg

Perpendicular distance (r) = 3 cm

Acceleration due to gravity (g) = 9.8 m/s² = 980 cm/s²

Factor of safety (f) = 1.5

Force (F) = m * g = 0.02 * 980 = 19.6 N

Torque = F * r * f = 19.6 * 3 * 1.5 = 88.2 kg-cm

Maximum current consumed by Servo Motor = 200 mA

|Sl.no|Motor Used|Torque|RPM|Current Consumption|Voltage Rated|
|-|-|-|-|-|-|
|1.|DC Motor|3.53|30|300 mA|12V|
|2.|Servo Motor|88.2|3000-5000|200 mA|5V|

**Battery capacity**

=Maximum current consumption * No of working hours

=300 * 2 * 3 + 200 * 1 *3

=2400 mAh
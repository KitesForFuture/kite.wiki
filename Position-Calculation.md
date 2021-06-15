# Idea
The foundation for all further steering decisions is the kite's knowledge about it's own orientation in the real word. Specifically, it needs to know how it's roll-, pitch- and yaw-axis are oriented relative to the real worlds gravity and surface. Our axis naming follows the convention for airplanes:

[[images/axes.png]]

The position information is stored in a 3x3 matrix:

<table>
  <tr>
    <th></th>
    <th>Roll</th>
    <th>Pitch</th>
    <th>Yaw</th>
  </tr>
  <tr>
    <th>Gravity</th>
    <td>1</td>
    <td>0</td>
    <td>0</td>
  </tr>
  <tr>
    <th>Surface</th>
    <td>0</td>
    <td>1</td>
    <td>0</td>
  </tr>
  <tr>
    <th>Surface</th>
    <td>0</td>
    <td>0</td>
    <td>1</td>
  </tr>
</table>

The table above shows the initial values the kite assumes when it is switched on. Going forward, the kite will constantly update this table based on gyroscope and acceleration measurements (see MPU6050 in [Sensors](https://github.com/KitesForFuture/kite/wiki/Sensors)). While a detailed calculation description can be found below, it is important to note that the kite primarily measures *movements* out of which it calculates a *deviation* which then is applied to the current state (table). This means the respective latest state can be understood as the result of a sequence of updates to the initial state. Hence it is crutial that during startup (when switched on), the physical kite position is aligned with the kite's assumption about it's physical position:

[[images/startup.jpg]]

The picture shows how the table maps to the physcal kite position.

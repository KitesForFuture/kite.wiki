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

## Axes naming conventions



This block contains the data for the actual doodle.

# SHEET1 header

<table>
  <tbody>
    <tr>
      <th>Offset
      </th>
      <th>Size
      </th>
      <th>Description
      </th>
    </tr>
    <tr>
      <td>0x00
      </td>
      <td>4 bytes
      </td>
      <td>Always 983A0000
      </td>
    </tr>
    <tr>
      <td>0x04
      </td>
      <td>4 bytes
      </td>
      <td>Number of strokes
      </td>
    </tr>
    <tr>
      <td>
      </td>
      <td>
      </td>
      <td>Padding to 0x40
      </td>
    </tr>
    <tr>
      <td>0x40
      </td>
      <td>N*4 bytes
      </td>
      <td>Strokes
      </td>
    </tr>
  </tbody>
</table>

# Stroke

Each stroke is 4 bytes long with the following format:

<table>
  <tbody>
    <tr>
      <th colspan="8">0x0
      </th>
    </tr>
    <tr>
      <td>0
      </td>
      <td>1
      </td>
      <td>2
      </td>
      <td>3
      </td>
      <td>4
      </td>
      <td>5
      </td>
      <td>6
      </td>
      <td>7
      </td>
    </tr>
    <tr>
      <td colspan="4">lower 4 bits of Y position
      </td>
      <td>?
      </td>
      <td>?
      </td>
      <td>?
      </td>
      <td>?
      </td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <th colspan="8">0x1
      </th>
    </tr>
    <tr>
      <td>0
      </td>
      <td>1
      </td>
      <td>2
      </td>
      <td>3
      </td>
      <td>4
      </td>
      <td>5
      </td>
      <td>6
      </td>
      <td>7
      </td>
    </tr>
    <tr>
      <td colspan="4">higher 4 bits of X position
      </td>
      <td colspan="4">higher 4 bits of Y position
      </td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <th colspan="8">0x2
      </th>
    </tr>
    <tr>
      <td>0
      </td>
      <td>1
      </td>
      <td>2
      </td>
      <td>3
      </td>
      <td>4
      </td>
      <td>5
      </td>
      <td>6
      </td>
      <td>7
      </td>
    </tr>
    <tr>
      <td>?
      </td>
      <td>Draw a line from this point to the next
      </td>
      <td>3D stroke
      </td>
      <td>?
      </td>
      <td colspan="4">lower 4 bits of X position
      </td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <th colspan="8">0x3
      </th>
    </tr>
    <tr>
      <td>0
      </td>
      <td>1
      </td>
      <td>2
      </td>
      <td>3
      </td>
      <td>4
      </td>
      <td>5
      </td>
      <td>6
      </td>
      <td>7
      </td>
    </tr>
    <tr>
      <td>?
      </td>
      <td>?
      </td>
      <td>?
      </td>
      <td>?
      </td>
      <td><b>Bold</b> stroke
      </td>
      <td colspan="3">Pen slot (usually 0 to 4)
      </td>
    </tr>
  </tbody>
</table>
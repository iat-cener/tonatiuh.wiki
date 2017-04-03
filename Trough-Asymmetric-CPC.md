Here you can find the parameters definition for the Trough Asymmetric CPC concentrator. This geometry concentrates the radiation into a tube, but the tube is not created when the shape is added to Tonatiuh scene.

<table>
<tr>
<td align='center'>
[[images/userguide/shapes/TroughAsymmetricCPC.png]]
</td>
</tr>
<tr>
<td align='center'>
<b>Figure 1.</b> Trough Asymmetric CPC view.</td>
</tr>
</table>


## Parameters ##

The parameter used to define the shape are:
  * _**rInt**_: Absorber tube radius.
  * _**rExt**_: Vacuum tube external radius.
  * _**acceptanceAngleCW (θccw)**_: Acceptance angle in clockwise direction (respect to the axis of the CPC).
  * _**acceptanceAngleCCW (θccw)**_: Acceptance angle in counterclockwise direction (respect to the axis of the CPC).
  * _**truncationAngle (talpha)**_: Truncation plane inclination respect to the horizontal axis.
  * _**truncationOrigin (t0)**_: Truncation plane origin height.
  * _**length**_: Shape length in the z direction.



The following images show the scheme to identify this parameters:



<table cellspacing='0' border='red 5px solid'>
<tr>
<td> [[images/userguide/shapes/SchemaAsymmetricCPC1.png]] </td>
<td> [[images/userguide/shapes/SchemaAsymmetricCPC2.png]] </td>
</tr>
<tr>
<td colspan=2 align='center'><b>Figure 2.</b> Trough Asymmetric CPC scheme.</td>
</tr>
</table>




***
[Type of Nodes](https://github.com/iat-cener/tonatiuh/wiki/Node-types-description) | [[User's Guide]] | [[Wiki Home|Home]]
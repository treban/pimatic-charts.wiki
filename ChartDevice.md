## ChartDevice

![chart image](https://raw.githubusercontent.com/treban/pimatic-charts/master/doc/chart.png)


| Option       |       typ     |  Description    |          Default     |
|--------------|-|---------------|----------------:|
| subtitle     |string|  left-aligned |           $1600 |
| col 2 is     | |     centered   |             $12 |
| col 3 is     | | right-aligned |              $1 |

	

string	Subtitle	
""
xlabel
string	X - label	
""
height
number	Chart height	
150
timerange
string	Time-range to display	
"1d"
legend
boolean	Show legend	
false
allowzoom
boolean	Allow zoom	
false
allowtrace
boolean	Allow mouse trace	
false
showdatalabels
boolean	Show data labels	
false
interval
number	Refresh interval in seconds. 0 = never	
0
variables
array of objects	Variables to display	
[]
 Elements
Option	Description	Default
name
string	Name for the corresponding variable	
expression
string	The expression to use to get the value. Can be just a variable name ($myVar), or a calculation ($myVar + 10)	
type
string	The type of the variable is fix	
chart
string	The type of the chart for this variable	
dashstyle
string	The type of dash style.	
yaxis
number	The yAxis reference	
0
step
boolean	Draw steps instead lines.	
false
yaxis
array of objects	yAxis	
[
  {
    "label": "",
    "unit": ""
  }
]
 Elements
Option	Description	Default
label
string	Label for y-axis	
unit
string	The unit of the value	
opposite
boolean	Draw y-axis on the right side	
false

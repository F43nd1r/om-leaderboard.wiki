### Cost (g)
Cost of all parts in the solution, as defined by the game.
### Cycles (c)
Cycles needed to run the solution to completion, as defined by the game.
### Area (a)
Area used by the solution when running to completion, as defined by the game.
Production puzzles don't show this value in game (unless you press P), but it is computed in the same way.
### Instructions (i)
Instructions on all arms, as defined by the game.
Repeat and return instructions are expanded to their actual contained instructions. The wait instruction is not counted.
Non-production puzzles don't show this value in game, but it is computed in the same way.
### Sum (g+c+a / g+c+i)
Sum of cost, cycles and area (or instructions in production puzzles).
### Sum4 (g+c+a+i)
Sum of cost, cycles, area and instructions.
### Height (h)
Number of rows in the area footprint of the solution.
Height is measured on all three axes, and the smallest value is taken. This means rotation of the solution doesn't matter.
image={{ location: heightExplanation, alt: "Height Explanation" }}
### Width (w)
Number of columns in the area footprint of the solution. Note that half hexes are possible in this metric (see image).
Width is measured on all three axes, and the smallest value is taken, same as height. This is often used to improve the aspect ratio of width gifs.
image={{ location: widthExplanation, alt: "Width Explanation" }}
### Bounding Hexagon (b)
Also known as "Bestagon". Side length of the smallest regular hexagon containing the area footprint of the solution.
image={{ location: boundingHexagonExplanation, alt: "Bounding Hexagon Explanation" }}
### Rate (r)
Average cycles between outputs. A solution which does not run indefinitely has no rate.
This is often referred to as throughput, but is actually equal to 1/throughput. RG is also sometimes referred to as COFT ("cost optimized full throughput")
### Overlap (O)
Solutions containing overlapped parts are classified as Overlap.
The rules of the game would imply that components (inputs, outputs, glyphs, arms) cannot overlap with one another. However, this restriction is not enforced by the solution file, and solutions which violate it can still be run and recorded in game.
Solutions with this behavior can be created using an external editor, or you can rotate an object, drag it off screen, shift click another object, and drag it in place, to achieve overlap within the game itself as shown in the video.
When running solutions with this exploit, it is highly encouraged to enable Hermit Mode in the options, so as not to overwrite your existing scores.
image={{ location: overlapExplanation, alt: "Overlap Explanation" }}
### Trackless (T)
Solutions containing no tracks are classified as trackless.

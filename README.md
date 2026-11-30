# EX.No.-2.2 CREATE A 3D SOLID MODEL FROM ISOMETRIC DRAWING
## Date :13-10-2026

## AIM: 

To create a 3Dmodel from the given isometric drawing using fusion 360 tool. 

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
1. Open Fusion 360, select New Design, then choose Create → Create Sketch.
 <img width="335" height="587" alt="Screenshot 2026-11-30 203647" src="https://github.com/user-attachments/assets/553e22aa-661f-4682-8c82-1c6ff66d9c17" />
  
2. Select the XY (Top) plane as the sketch plane.
3. Use Center Rectangle and draw a 56 × 36 mm rectangle centred on the origin.
<img width="307" height="557" alt="Screenshot 2026-11-30 203950" src="https://github.com/user-attachments/assets/9a908559-f8d7-4d61-b924-338470ab0cfa" />

4. Use Center Point Arc to draw an R18 arc on each short side, with the arc centre at the midpoint of that side.
5. Use Trim (T) to remove the short side lines lying inside the arcs, leaving a 92 mm long slot-shaped plate outline.
<img width="220" height="300" alt="Screenshot 2026-11-30 203908" src="https://github.com/user-attachments/assets/e237368c-62d1-432d-a72e-701f0fc0a10c" />

6. Draw a Ø16 circle at the centre of each arc and apply the Concentric constraint. Click Finish Sketch.
<img width="247" height="417" alt="Screenshot 2026-11-30 203935" src="https://github.com/user-attachments/assets/2e60b0ec-3bf3-475b-9817-70e9da46748f" />

7. Use Extrude on the profile with a distance of 8 mm to form the base plate.

8. Create a new sketch on the top face of the plate and draw a 40 × 10 mm rectangle. Centre it along the length, with its back edge flush with the straight back edge of the plate. Click Finish Sketch.
<img width="235" height="210" alt="Screenshot 2026-11-30 203717" src="https://github.com/user-attachments/assets/7cf46ebc-7d36-4f37-b7fa-1800d85c1fdc" />

9. Extrude the rectangle by 32 mm to form the vertical block.

10. Create a new sketch on the YZ plane through the centre of the block. Draw a right-angled triangle with a 32 mm vertical side and a base of about 25 mm along the plate. Click Finish Sketch.

11. Extrude the triangle using the Symmetric option with 12 mm (6 mm each side) to form the supporting rib.

12. Create a new sketch on the top face of the block. About 30 mm behind the block, on the length centreline, draw a Ø30 circle and a concentric Ø20 circle.
13. Draw a line from the top corner of the block tangent to the Ø30 circle (apply the Tangent constraint). Use Mirror to copy it to the other side and close the profile along the block edge. Click Finish Sketch.
 <img width="307" height="215" alt="Screenshot 2026-11-30 203920" src="https://github.com/user-attachments/assets/6523d4ca-bad6-4320-9dac-dcc40ce86da8" />
   
14. Extrude the arm profile (outside the Ø30 circle) by 10 mm downward, so it is flush with the top of the block.

15. Extrude the ring between Ø30 and Ø20 using Symmetric with 20 mm (10 mm each side) to form the boss, keeping the Ø20 hole open.

16. Use Inspect → Measure to check 92, 56, 40, 32, 8, Ø36, Ø16, Ø30 and Ø20 against the given drawing.

17. Rotate to the isometric view, compare it with the given drawing, and save the model.


## INPUT:
![image](https://user-images.githubusercontent.com/113594316/198523331-05ace360-502b-4569-b9b4-31c60e3cd554.png)

Output:
<img width="1082" height="825" alt="WhatsApp Image screenshot" src="https://github.com/user-attachments/assets/66e0d005-4bed-4cb8-9355-70740e38132e" />

<img width="603" height="562" alt="Screenshot 2026-11-30 212934" src="https://github.com/user-attachments/assets/64e4dcfa-a843-4ef1-8f53-22db409a09e4" />


## RESULT: 
Thus, the 3D model is created from given isometric drawing.



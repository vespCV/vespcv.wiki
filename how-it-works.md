# Flow diagram
```
+------------------+
|    Raspberry Pi. |
|    Power On      |
+------------------+
          |
          v
+------------------+
|   Capture Image   |
+------------------+
          |
          v
+------------------+
|  Perform Inference|
|   YOLO11s model.  |   
+------------------+
          |
          v
+------------------+
| Is it V velutina?|
+------------------+
          |
     +----+----+
     |         |
    Yes       No
     |         |
     v         v
+------------------+   
| Log Annotated    |
| and Unannotated  |
| Images           |
+------------------+
          |
          v
+------------------+
| Display Images in |
|       GUI        |
+------------------+
          |
          v
+------------------+
| Is Confidence >   |
|    Threshold?     |
+------------------+
          |
     +----+----+
     |         |
    Yes       No
     |         |
     v         v
+------------------+   
| Is Email Button   |
|      Blue?        |
+------------------+
          |
     +----+----+
     |         |
    Yes       No
     |         |
     v         v
+------------------+   
|     Send Email    |
+------------------+
          |
          v
+------------------+
| Is GPIO Button    |
|      Red?         |
+------------------+
          |
     +----+----+
     |         |
    Yes       No
     |         |
     v         v
+------------------+   
| Activate GPIO Pin |
|   for X seconds   |
+------------------+
          |
          v
+------------------+
|   Wait 15 seconds |
+------------------+
          |
          v
       (Repeat Process)
```
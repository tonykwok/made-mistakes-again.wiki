* RGB-XYZ.mac (Maxima Algebra System)

```

/* sRGB <-> XYZ */
A:matrix([64/33,3/6,15/6],[1,1,1],[3/33,1/6,79/6]);
B:matrix([3127/3290],[1],[3583/3290]);
C:invert(A) . B;
D:matrix([C[1,1],0,0],[0,C[2,1],0],[0,0,C[3,1]]);

print("SRGB: RGB -> XYZ");
M:A . D;
float(M);
print("SRGB: XYZ -> RGB");
N:invert(M);
float(N);

/* Display P3 <-> XYZ */
A:matrix([68/32,265/690,15/6],[1,1,1],[0,45/690,79/6]);
B:matrix([3127/3290],[1],[3583/3290]);
C:invert(A) . B;
D:matrix([C[1,1],0,0],[0,C[2,1],0],[0,0,C[3,1]]);

print("Display P3: RGB -> XYZ");
M:A . D;
float(M);

print("Display P3: RGB -> sRGB");
T:N . M;
float(T);

N:invert(M);
print("Display P3: XYZ -> RGB");
float(N); /* XYZ -> RGB */


/* BT2020 RGB <-> XYZ */
A:matrix([708/292,170/797,131/46],[1,1,1],[0,33/797,823/46]);
B:matrix([3127/3290],[1],[3583/3290]);
C:invert(A) . B;
D:matrix([C[1,1],0,0],[0,C[2,1],0],[0,0,C[3,1]]);

print("BT2020: RGB -> XYZ");
M:A . D;
float(M);

print("BT2020: XYZ -> RGB");
N:invert(M);
float(N);
```




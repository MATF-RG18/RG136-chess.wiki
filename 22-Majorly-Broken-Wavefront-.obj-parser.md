Note: This commit was scrapped because I couldn't figure out why it was buggy. I'm leaving it here in hopes that I'll come back to it in the future or that someone will enlighten me. So I'll leave a short rundown of what's going on for that glorious benefactor, or at least future me.

This is the format of .obj files (that I was using at least, they can have more variables if you don't make something as simplistic):

### Header

```
# Blender v2.80 (sub 75) OBJ File: 'bishop.blend'
# www.blender.org
mtllib bishop.mtl
o Curve.002
```

This we essentially skip, this is some metainfo, as well as including the material file from the local path and things like that. Not relevant for what we're trying to do.

### Vertices

```
v 0.007466 0.000000 -0.051694
v 0.007450 0.000000 -0.051205
v 0.007402 0.000000 -0.050722
v 0.007323 0.000000 -0.050245
v 0.007213 0.000000 -0.049775
v 0.007073 0.000000 -0.049314
v 0.006903 0.000000 -0.048864
v 0.006705 0.000000 -0.048426
v 0.006478 0.000000 -0.048002
v 0.006224 0.000000 -0.047592
...
```

This next section includes a list of 3D vertices. Each vertex begins with a letter v, signifying what the rest of the line is going to contain, followed by three floating point numbers.

### Vertex Normals

```
vn 0.0000 -1.0000 0.0000
vn 0.0000 1.0000 0.0000
vn 0.0000 1.0000 -0.0001
vn 0.0000 1.0000 -0.0004
vn 0.0000 1.0000 0.0001
vn 0.0000 1.0000 0.0014
vn 0.8496 0.0000 0.5274
vn 0.4124 0.0000 -0.9110
vn 0.1832 0.0000 0.9831
vn 0.0049 0.0000 1.0000
vn 0.8594 0.0000 -0.5113
vn -0.8133 0.0000 0.5818
vn -0.4708 0.0000 -0.8822
vn -0.1035 0.0000 0.9946
...
```

This section contains a list of vertex normals, much in the same format as the last section.

### Faces

```
f 240//1 241//1 242//1
f 240//1 242//1 243//1
f 239//1 240//1 243//1
f 239//1 243//1 244//1
f 238//1 239//1 244//1
f 238//1 244//1 245//1
f 237//1 238//1 245//1
f 237//1 245//1 246//1
f 236//1 237//1 246//1
f 236//1 246//1 247//1
f 235//1 236//1 247//1
f 235//1 247//1 248//1
f 234//1 235//1 248//1
...
```

Now comes the tricky bit. For some Godforsaken reason, vertices and normals aren't listed in the order they actually appear in polygons, but rather randomly. This section is used to decipher which normal belongs to which vertex and which vertices form a triangle respectively.

If we have `a//b`, `a` is the index of the vertex that we're looking for (if the previously listed vertexes were indexed in the order in which they appear in), and `b` is the index of the corresponding vertex normal. So we get three vertices that form a triangle, and their respective normals, per line.

Note: If textures were included it would contain another number between the two slashes (/) for texture index.

### My Majorly Broken Parser

#### Class

```c++
class ObjHandler{
	public:
		~ObjHandler();
		void loadModel(const char* fileName);

		void draw();
		
		typedef struct Vector3f{
			float x;
			float y;
			float z;
		} Vector3f;

		typedef struct Vector2f{
			float x;
			float y;
		} Vector2f;

	private:
	    vector<Vector3f*> vertices;
	    //vector<Vector2f> textureOrd;
            vector<int*> indices;
	    vector<Vector3f*> normalsOrd;

	    static vector<int*> tokenizeF(string s);
};
```
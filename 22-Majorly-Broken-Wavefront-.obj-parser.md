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

#### loadModel()

The function was supposed to open the .obj file, parse its contents, and save them into their respective class fields. However, it consistently causes some sort of memory corruption that I think is on the heap and that, when debugged at different PCs, causes an error at different lines of code.

```c++
void ObjHandler::loadModel(const char* fileName){
```

The function receives the full local file name of the .obj file (with folder and extension).

```c++
    //reset values if reloading
    for(Vector3f* vertex : vertices)
        delete vertex;
    for(Vector3f* norm : normalsOrd)
        delete norm;
    for(int* ind : indices)
        delete ind;

    vertices.resize(0);
    //textureOrd.resize(0);
    indices.resize(0);
    normalsOrd.resize(0);
```

In case we, for whatever reason, need to load a model again into a certain ObjHandler, this part is included in the beginning to free memory and reset all vector sizes to 0.

```c++
    ifstream  file;
    file.open(fileName, ios::in );
    if(file.fail()){
        cout << "Error opening file" << endl;
        exit(EXIT_FAILURE);
    }
```

Opening `ifstream` to read input from the file.

```c++
    vector<Vector3f*> normals;

    vector<string> lines;
    vector<string> tokens; 

    string intermediate; 
      
    while(getline(file, intermediate)){
        lines.push_back(intermediate);
    }
```

Reading the file line by line and pushing those lines into a vector of lines.

```c++
    for(string line : lines){
        stringstream ss;
        ss << line;
        while(getline(ss, intermediate, ' ')){
            tokens.push_back(intermediate);
        }
    }
```

For every line we've read, we put it into a `stringstream` and separate it on whitespaces, thus tokenizing it.

```c++
    vector<int*> vertex1;
    vector<int*> vertex2;
    vector<int*> vertex3;
    
    bool vMode = false;
    bool vnMode = false;
    bool fMode = false;
```

In this next section, we're going to be reading the tokens we've managed to get from the file, and whenever we run into "v" (activate vMode) or "vn" (activate vnMode) we're going to save them into `vertices` and `normals` vectors. When we find an "f" we're going to read its contents and then align proper vertexes with their respective normals, and update `indices` vector which tells us in which order we are to make the triangles. The program breaks somewhere in here.

```c++
    unsigned i=0;
    for(i=0; i<tokens.size(); i++){

        //cout << tokens[i] << " ";

        if(tokens[i] == "v"){
            //cout << "v ";
            vMode = true;
        }
        //else if(type == "vt"){
        //    vtMode = true;
        //}
        else if(tokens[i] == "vn"){
            //cout << "vn ";
            vnMode = true;
        }
        else if(tokens[i] == "f"){
            //cout << "f ";
            fMode = true;
        }
        else if(!vMode && /*!vtMode &&*/ !vnMode && !fMode){
            //cout << tokens[i] << " ";
            vMode = false;
            vnMode = false;
            fMode = false;
            continue;
        }

        if(vMode){
            float x = stof(tokens[i+1]);
            float y = stof(tokens[i+2]);
            float z = stof(tokens[i+3]);
            vertices.push_back(new Vector3f{x,y,z});
            vMode = false;
        }
        //else if(vtMode){
        //    float x = stof(tokens[i]);
        //    float y = stof(tokens[i+1]);
        //    texture.push_back({x,y});
        //}
        else if(vnMode){
            float x = stof(tokens[i+1]);
            float y = stof(tokens[i+2]);
            float z = stof(tokens[i+3]);
            normals.push_back(new Vector3f{x,y,z});
            vnMode = false;
        }
        else if(fMode){
            fMode = false;

            normalsOrd.resize(vertices.size());

            vertex1 = tokenizeF(tokens[i+1]);
            vertex2 = tokenizeF(tokens[i+2]);
            vertex3 = tokenizeF(tokens[i+3]);

            indices.push_back(vertex1[0]);
            indices.push_back(vertex2[0]);
            indices.push_back(vertex3[0]);

            normalsOrd[*vertex1[0]] = normals[*vertex1[1]];
            normalsOrd[*vertex2[0]] = normals[*vertex2[1]];
            normalsOrd[*vertex3[0]] = normals[*vertex3[1]];

            for(int* i : vertex1)
                delete i;
            for(int* i : vertex2)
                delete i;
            for(int* i : vertex3)
                delete i;

            vertex1.resize(0);
            vertex2.resize(0);
            vertex3.resize(0);
        }
    }

    file.close();
}
```

#### tokenizeF()

As the name would imply, this function is meant to parse that nasty `a//b` structure.

```c++
vector<int*> ObjHandler::tokenizeF(string s){
    vector<int*> res;

    int* a = new int;
    int* b = new int;

    *a = 0;
    *b = 0;

    bool delim = false;
    for(char c : s){
        if(c=='/'){
            delim = true;
            continue;
        }

        if(!delim){
            *a = *a*10 + (c - '0');
        }
        else{
            *b = *b*10 + (c - '0');
        }
    }

    res.push_back(a);
    res.push_back(b);

    return res;
}
```


#### draw()

There's a function for drawing out what we've read, provided that we read it properly, which we did not.

```c++
void ObjHandler::draw(){
    glBegin(GL_TRIANGLES);
        for(unsigned i=0; i<indices.size(); i++){
            //cout << "vertex" << endl;
            glVertex3f(vertices[i]->x, vertices[i]->y, vertices[i]->z);
            glNormal3f(normalsOrd[i]->x, normalsOrd[i]->y, normalsOrd[i]->z);
        }
    glEnd();
}
```
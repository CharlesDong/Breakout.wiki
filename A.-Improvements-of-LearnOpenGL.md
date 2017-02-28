Like I said before, there's already a Breakout (2D game) tutorial on LearnOpenGL (https://learnopengl.com). So why I rewrite it? That's because the Breakout code on LearnOpenGL has lots of places to improve. Here are some places.

Sorry to Joey, the author of LearnOpenGL.

## 1. Naming

```c++
class Game
{
public:
        // Game state
        GameState  State;	
        GLboolean  Keys[1024];
        GLuint	   Width, Height;
        // Constructor/Destructor
        Game(GLuint width, GLuint height);
        ~Game();
        // Initialize game state (load all shaders/textures/levels)
        void Init();
        // GameLoop
        void ProcessInput(GLfloat dt);
        void Update(GLfloat dt);
        void Render();
};
```

The naming is not good. Usually a variable or function name will start with a lowercase letter, but here they all start with uppercase letter! Maybe you'll say that some people (e.g. Microsoft and GLM) uses this style, but what about this?

```c++
class Texture2D
{
public:
    GLuint ID;
    GLuint Width, Height;
    GLuint Internal_Format;
    GLuint Image_Format;
    GLuint Wrap_S;
    GLuint Wrap_T;
    GLuint Filter_Min;
    GLuint Filter_Max;
    
    Texture2D();
    void Generate(GLuint width, GLuint height, unsigned char* data);
    void Bind() const;
};
```

I'm sure variable names such as `Internal_Format`, `Image_Format` are not good at all.

## 2. 
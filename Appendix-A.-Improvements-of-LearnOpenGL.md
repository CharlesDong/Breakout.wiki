Like I said before, there's already a Breakout (2D game) tutorial on LearnOpenGL (https://learnopengl.com). So why I rewrite it? That's because the Breakout code on LearnOpenGL has lots of places to improve. Here are some places.

Sorry to Joey de Vries, the author of LearnOpenGL.

## 1. Naming

```c++
class Game
{
public:
        GameState  State;	
        GLboolean  Keys[1024];
        GLuint	   Width, Height;

        Game(GLuint width, GLuint height);
        ~Game();

        void Init();
        void ProcessInput(GLfloat dt);
        void Update(GLfloat dt);
        void Render();
};
```

The naming is not good. Usually a variable or a function name will start with a lowercase letter, but here they all start with uppercase letter! Maybe you'll say that some people (e.g. Microsoft and GLM) uses this style, but what about this?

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
    ...
};
```

I'm sure variable names such as `Internal_Format`, `Image_Format` are not good at all.

## 2. Class member accessibility

Maybe you have found it out already, lots of class members have 'public' as their accessibility. Take the `Game` class for example:

```c++
class Game
{
public:
        GameState  State;	
        GLboolean  Keys[1024];
        GLuint	   Width, Height;

        Game(GLuint width, GLuint height);
        ~Game();
...
};
```

See? The class members `State`, `Keys`, `Width` and `Height` are 'public'. If you know a little about object-oriented programming (OOP) you'll know that class members should be 'private' and provide some methods to get these members, because class is used to encapsulate data! Set all members to 'public' is against the whole idea of OOP!

## 3. Passing extra arguments

I found that the Breakout code on LearnOpenGL passes extra arguments. Take `ParticleGenerator` for example. The following is part of the `ParticleGenerator` class definition:

```c++
class ParticleGenerator
{
public:
    ParticleGenerator(Shader shader, Texture2D texture, GLuint amount);
    ...
};
```

And in `Game::Init()`:

```c++
Particles = new ParticleGenerator(
    ResourceManager::GetShader("particle"), 
    ResourceManager::GetTexture("particle"), 
    500);
```

The `amount` parameter is extra since the particle amount is fixed (500). If it's fixed, it can be directly set in the constructor of `ParticleGenerator`.

And this (in `Game::Render()`):

```c++
Effects->Render(glfwGetTime());
```

Passing the current time is extra too. You can directly call `glfwGetTime()` in `PostProcessor::Render()`!

## 4. Passing objects by value

```c++
class BallObject : public GameObject
{
public:
    GLfloat   Radius;
    GLboolean Stuck;
    
    BallObject();
    BallObject(glm::vec2 pos, GLfloat radius, glm::vec2 velocity, Texture2D sprite);

    glm::vec2 Move(GLfloat dt, GLuint window_width);
    
    void      Reset(glm::vec2 position, glm::vec2 velocity);
};
```

If you learned a bit about C++ classes, you'll know that when passing an object it's recommanded to pass it by reference, not by value. If you pass an object by value, C++ will construct a new object that equals to the object you want to pass, and pass the new object. This will waste some time. But if you pass an object by reference C++ will directly pass the object itself!

Luckily, there aren't many problems like these now (Mar 1, 2017).

## 5. The 'const' qualifier

The following is the `Shader` class definition:

```c++
class Shader
{
public:
    GLuint ID; 
    
    Shader() { }
    Shader  &Use();
    
    void    Compile(const GLchar *vertexSource, const GLchar *fragmentSource, const GLchar *geometrySource = nullptr);
    
    void    SetFloat    (const GLchar *name, GLfloat value, GLboolean useShader = false);
    void    SetInteger  (const GLchar *name, GLint value, GLboolean useShader = false);
    void    SetVector2f (const GLchar *name, GLfloat x, GLfloat y, GLboolean useShader = false);
    void    SetVector2f (const GLchar *name, const glm::vec2 &value, GLboolean useShader = false);
    void    SetVector3f (const GLchar *name, GLfloat x, GLfloat y, GLfloat z, GLboolean useShader = false);
    void    SetVector3f (const GLchar *name, const glm::vec3 &value, GLboolean useShader = false);
    void    SetVector4f (const GLchar *name, GLfloat x, GLfloat y, GLfloat z, GLfloat w, GLboolean useShader = false);
    void    SetVector4f (const GLchar *name, const glm::vec4 &value, GLboolean useShader = false);
    void    SetMatrix4  (const GLchar *name, const glm::mat4 &matrix, GLboolean useShader = false);
private:
    void    checkCompileErrors(GLuint object, std::string type); 
};
```

In this class, there's only an `ID` member, and only `Compile()` needs to change the value of `ID`. So the rest of the methods should add the `const` qualifier, because they don't need to change the value of `ID`!

Also, I found that although now the author passes objects by references, but he uses normal references instead of const references. If you changed the value of an argument and this argument is a normal reference, it's value will be changed!

## 6. Memory wasting

The author used a collection of `GameObject` to store the brick data. So what's `GameObject`'s definition?

```c++
class GameObject
{
public:
    glm::vec2   Position, Size, Velocity;
    glm::vec3   Color;
    GLfloat     Rotation;
    GLboolean   IsSolid;
    GLboolean   Destroyed;

    Texture2D   Sprite;	

    GameObject();
    GameObject(glm::vec2 pos, glm::vec2 size, Texture2D sprite, glm::vec3 color = glm::vec3(1.0f), glm::vec2 velocity = glm::vec2(0.0f, 0.0f));

    virtual void Draw(SpriteRenderer &renderer);
};
```

See, too much memory is wasted! If I'm the author I will define another class to store the brick data, like this:

```c++
class Brick
{
private:
    int id; // maybe even other smaller types, like 'char'
    // methods to query infomation by brick ID
    glm::vec3 getColor() const;
    ...
public:
    Brick(int id);
    void draw(const SpriteRenderer & renderer) const;
    ...
};
```

Actually, the author wants to use `GameObject` to represent any object in the game. But to a brick that's too much. `Velocity` and `Rotation` is extra, since a brick can't move or rotate. Every brick has the same size, so `Size` is extra. You can directly get the `Color` and `Sprite` from its ID (a destroyed block's ID is 0, a solid block's ID is 1, and so on), so they're extra. `IsSolid` and `Destroyed` are also extra...

Almost everything is extra! It seems like only a brick ID is needed.

Another example is the `Keys` array in the `Game` class:

```c++
class Game
{
public:
    ...
    GLboolean Keys[1024];
    ...
};
```

First, if you opened the GLFW 3 header some day (for any purpose, e.g. 'for fun'), you will find there's a constant called `GLFW_KEY_LAST` in it, represents the biggest GLFW key code:

```c++
#define GLFW_KEY_LAST GLFW_KEY_MENU
```

What's the value of `GLFW_KEY_MENU`?

```c++
#define GLFW_KEY_MENU 348
```

So, only a size of 349 is needed! Also there's no need to store this array, because GLFW has already stores it for you. You can directly use the `glfwGetKey()` function to know if a key is pressed by the following code:

```c++
if (glfwGetKey(window, GLFW_KEY_ESCAPE) == GLFW_PRESS) // if Escape key is pressed
{
    // do something
}
```

## 7. Overusing of OpenGL types

I found that the author likes to use OpenGL types instead of C++ types even though it's not needed. So when it's needed? I think if you need to pass a variable to an OpenGL function, then this variable should be declared as some OpenGL type. Otherwise, declare it with C++ types!

I don't want to list any code now, you can find a lot examples in the previous code. For example, the `amount` parameter of `ParticleGenerator`'s constructor, the `Keys` array of `Game` class, the `Stuck` member of `Ball` class...

Also I want to say, `GLboolean` is not a typedef of `bool`, but a typedef of `char`, since there's no `bool` in C (OpenGL is written in C)!

## 8. Overusing of STL

C++ provides us with STL. Sometimes we need to use it because it brings us convenience. But I found that the author is a bit overusing it.

For example, the author uses a `tuple` to store a collision state:

```c++
typedef std::tuple<GLboolean, Direction, glm::vec2> Collision;
```

And access its members like this (in `Game::DoCollisions()`):

```c++
Collision collision = CheckCollision(*Ball, box);
if (std::get<0>(collision)) // if collision is true
{
    ...
    Direction dir = std::get<1>(collision);
    glm::vec2 diff = std::get<2>(collision);
    ...
}
```

Code such as `std::get<0>(collision)` are not straightforward at all! If I'm the author, maybe I'll use a simple `struct` to store the collision state:

```c++
struct Collision
{
    bool collided;
    Direction direction;
    glm::vec2 difference;
};
```

And get collision information like this:

```c++
Collision collision = CheckCollision(*Ball, box);
if (collision.collided)
{
    ...
    // get the direction through collision.direction
    // difference through collision.difference
}
```

Also in the `GameLevel` class, a `vector` is used to store the bricks:

```c++
class GameLevel
{
public:
    std::vector<GameObject> Bricks;
    ...
}
```

In every level the number of bricks is fixed, but `vector` is used to simulate an array that has an uncertain length. So the `vector` shouldn't be used.

## Summary

Okay, that's almost all.

I'm not saying these to disparage the author, Joey de Vries. Actually, I like his tutorial. But there's really a lot of problems in the Breakout code. So I think it's necessary to point out the places in the code that need to improve.

Joey, sorry to you again. Hope you can correct them! :)
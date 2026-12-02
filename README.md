<p align="left">
  <a href="https://github.com/shwet46">
    <img src="https://readme-typing-svg.demolab.com?font=Google+Sans&weight=600&size=30&duration=3000&pause=1000&color=FF66A3&center=false&vCenter=true&repeat=true&width=650&height=60&lines=Hi,+I'm+Shweta+Behera+%F0%9F%8C%B8;Software+Engineer;Mumbai,+India+%F0%9F%93%8D" alt="Typing animation" />
  </a>
</p>

```cpp
#include <bits/stdc++.h>
using namespace std;

class shwet46 {
public:
    string name     = "Shweta Behera";
    string role     = "Software Engineer";
    string location = "Mumbai, India";

    vector<string> languages = {
        "C++", "Python", "TypeScript", "JavaScript",
        "SQL", "Pro*C/C++", "Java", "Dart"
    };
    vector<string> frameworks = {
        "React.js", "Next.js", "Node.js", "Express.js", "FastAPI",
        "Flask", "Flutter", "LangChain"
    };
    vector<string> databasesAndCloud = {
        "PostgreSQL", "MongoDB", "Neo4j",
        "Pinecone", "Google Cloud Platform (GCP)", "Docker", "Linux"
    };

    void introduce() const {
        cout << "Hi, I'm " << name << " - " << role
             << " | " << location << "\n";
        show("Languages", languages);
        show("Frameworks & Libraries", frameworks);
        show("Databases & Cloud", databasesAndCloud);
    }

private:
    static void show(const string& title, const vector<string>& items) {
        cout << "\n" << title << ":\n";
        for (const auto& item : items) cout << "  - " << item << "\n";
    }
};

int main() {
    shwet46 me;
    me.introduce();
    return 0;
}
```

```text
             .-~~-.
           .'  ()  '.            ,  ,
    _      (  @@@@  )   wWWWw    |\/|     @@@@               _
  _(_)_     '.  \/ .'   (___)    \  /    @@()@@   vVVVv    _(_)_
 (_)@(_)      '-||-'      Y       \/      @@@@    (___)   (_)@(_)
   (_)\        \||       \|/      ||       |        Y       (_)\
     `|/        ||/       |      /||\     \|       \|/        `|/
      |/        ||       \|/      ||       |/       |          |
  \|/ \|/ \|/ \|/ \|/ \|/ \|/ \|/ \|/ \|/ \|/ \|/ \|/ \|/ \|/ \|/ 
 ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
               ~ ~ ~  grow, bloom, ship code  ~ ~ ~              
```

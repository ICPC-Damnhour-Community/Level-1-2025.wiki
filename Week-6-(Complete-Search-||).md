# Complete Search using Bitmasks

Welcome to **Week 6**! This week, we dive deeper into **Complete Search**, this time through the powerful tool of **Bitmasks**. Bitmasks allow us to efficiently represent subsets, states, and choices using bits — making them a key technique in competitive programming. Mastering **bitwise operations** and the `bitset` STL class in C++ will not only help you solve current problems more efficiently, but will also prepare you for future topics like **combinatorics**, **DP state modeling**, and **algorithmic optimizations**.

---

## 📚 **Resources**

| 📝 **Topic**                                        | **Type**    | 🔗 **Link**                                                                 |
|-----------------------------------------------------|-------------|------------------------------------------------------------------------------|
| **2023 Session (Bitwise & Bitmasking)**             | 🎬 Video     | [▶ Watch Here](https://www.youtube.com/watch?v=YUdHQzt77jI)                 |
| **Bitwise Operations for Beginners**                | 📄 Blog      | [Read Here](https://codeforces.com/blog/entry/73490)                        |
| **Bitwise Ops (Video Explainer)**                   | 🎬 Video     | [▶ Watch](https://www.youtube.com/watch?v=xXKL9YBWgCY)                      |
| **Bitwise: popcount & bitsets**                     | 📄 Blog      | [Read Here](https://codeforces.com/blog/entry/73558)                        |
| **popcount & bitsets (Video)**                      | 🎬 Video     | [▶ Watch](https://www.youtube.com/watch?v=jqJ5s077OKo&list=PLl0KD3g-oDOHpWRyyGBUJ9jmul0lUOD80) |
| **Bits in Arabic (Dr. Mostafa Saad)**               | 🎬 Video     | [▶ Watch](https://www.youtube.com/watch?v=ldwGf-iVsdU)                      |
| **Bitmasks for Beginners**                          | 📄 Blog      | [Read Here](https://codeforces.com/blog/entry/18169)                        |
| **Submask Enumeration (CP-Algorithms)**             | 📄 Article   | [Read Here](https://cp-algorithms.com/algebra/all-submasks.html)           |
| **USACO Guide: Intro to Bitwise Operators**         | 📄 Guide     | [Explore Here](https://usaco.guide/silver/intro-bitwise?lang=cpp)          |
| **USACO Guide: Complete Search Using Bitmask**      | 📄 Guide     | [Explore Here](https://usaco.guide/bronze/complete-rec?lang=cpp)           |


---

## 🎥 Lecture Session

| 📝 **Topic**              | 🔗 **Link**                                                                 |
|----------------------------|------------------------------------------------------------------------------|
| 🎬 **Recording**           | [Watch](https://www.youtube.com/watch?v=YUdHQzt77jI)                         |
| 📄 **Slides**              | [View](https://icpc-damnhour-community.github.io/Level-1-2025/Week-06/Lecture/Slides.html) |
| 🔍 **Problems**            | Coming Soon                                                                 |
| 💻 **Codes and Solutions** | [Codes](https://github.com/example)                                         |

---

## 📄 Practice Sheet

- **Sheet Link**: [Access Problem Sheet](https://vjudge.net/contest/725417)

### **Problems**

| 🔍 **Problem Name** | 🎥 **Video Solution** | 💻 **Code Solution** |
|---------------------|-----------------------|----------------------|
| **A -**  Don't leave me | [Watch Solution](https://www.youtube.com/watch?v=MXoucaGMFBc&t=403s) | [Code](https://github.com/ICPC-Damnhour-Community/Level-1-2025/blob/main/Week-6/Upsolving/A.cpp) |
| **B -**  The last order | [Watch Solution](https://www.youtube.com/watch?v=MXoucaGMFBc&t=1795s) | [Code](https://github.com/ICPC-Damnhour-Community/Level-1-2025/blob/main/Week-6/Upsolving/B.cpp) |
| **C -**  Raising Bacteria | [Watch Solution](https://www.youtube.com/watch?v=MXoucaGMFBc&t=2871s) | [Code](https://github.com/ICPC-Damnhour-Community/Level-1-2025/blob/main/Week-6/Upsolving/C.cpp) |
| **D -**  SUMdamental Decomposition | [Watch Solution](https://www.youtube.com/watch?v=MXoucaGMFBc&t=3156s) | [Code](https://github.com/ICPC-Damnhour-Community/Level-1-2025/blob/main/Week-6/Upsolving/D.cpp) |
| **E -**  And It's Non-Zero | [Watch Solution](https://www.youtube.com/watch?v=MXoucaGMFBc&t=3871s) | [Code](https://github.com/ICPC-Damnhour-Community/Level-1-2025/blob/main/Week-6/Upsolving/E.cpp) |
| **F -**  Bits | [Watch Solution](https://www.youtube.com/watch?v=HGzjFF_uY8w&t=0s) | [Code](https://github.com/ICPC-Damnhour-Community/Level-1-2025/blob/main/Week-6/Upsolving/F.cpp) |
| **G -**  Maximizing XOR | [Watch Solution](https://www.youtube.com/watch?v=HGzjFF_uY8w&t=640s) | [Code](https://github.com/ICPC-Damnhour-Community/Level-1-2025/blob/main/Week-6/Upsolving/G.cpp) |
| **H -**  Maximal AND | [Watch Solution](https://www.youtube.com/watch?v=HGzjFF_uY8w&t=1310s) | [Code](https://github.com/ICPC-Damnhour-Community/Level-1-2025/blob/main/Week-6/Upsolving/H.cpp) |
| **I -**  AND, OR and square sum | [Watch Solution](https://www.youtube.com/watch?v=HGzjFF_uY8w&t=2340s) | [Code](https://github.com/ICPC-Damnhour-Community/Level-1-2025/blob/main/Week-6/Upsolving/I.cpp) |
| **J -**  Range Xor Queries | [Watch Solution](https://www.youtube.com/watch?v=HGzjFF_uY8w&t=3485s) | [Code](https://github.com/ICPC-Damnhour-Community/Level-1-2025/blob/main/Week-6/Upsolving/J.cpp) |
| **K -**  Bars | [Watch Solution](https://www.youtube.com/watch?v=u3nbXFE3p8A&t=0s) | [Code](https://github.com/ICPC-Damnhour-Community/Level-1-2025/blob/main/Week-6/Upsolving/K.cpp) |
| **L -**  Lucky Sum | [Watch Solution](https://www.youtube.com/watch?v=u3nbXFE3p8A&t=585s) | [Code](https://github.com/ICPC-Damnhour-Community/Level-1-2025/blob/main/Week-6/Upsolving/L.cpp) |
| **M -**  Penalty | [Watch Solution](https://youtu.be/M0MG7yqnXW8?si=hsbMiJQmfIkLM5qP&t=0s) | [Code](https://github.com/ICPC-Damnhour-Community/Level-1-2025/blob/main/Week-6/Upsolving/M.cpp) |
| **N -**  Maximum Subsequence | [Watch Solution](https://youtu.be/M0MG7yqnXW8?si=hsbMiJQmfIkLM5qP&t=1062s) | [Code](https://github.com/ICPC-Damnhour-Community/Level-1-2025/blob/main/Week-6/Upsolving/N.cpp) |


---

## 🏆 Weekly Contest

- **Contest Link:** [Access Codeforces Problems](https://codeforces.com/group/XrukgLUfWn/contests/example)
- **Problems Overview:**

| 🔍 Problem | 🎥 Video Tutorial | 🔗 Code Solution |
|------------|-------------------|------------------|
| **A - Contest Problem A** | [Watch Solution](https://youtu.be/) | [Code](https://github.com/example) |
| **B - Contest Problem B** | [Watch Solution](https://youtu.be/) | [Code](https://github.com/example) |
| **C - Contest Problem C** | [Watch Solution](https://youtu.be/) | [Code](https://github.com/example) |
| **D - Contest Problem D** | [Watch Solution](https://youtu.be/) | [Code](https://github.com/example) |

---

## 💬 Community Support

Join the discussion and ask your questions in our Discord’s **#community-chat**. We’re here to help and support your learning journey! 💬

---

✨ **Bitmasks are more than just 0s and 1s — they're tools to solve problems smartly! Keep exploring and practicing!** ⚡

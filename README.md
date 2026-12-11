
<div align="center">

# Hi there, I'm Jonel Cailo 👋

**BS Information Technology Student | Aspiring Developer**  
📍 Calbayog City, Samar, Philippines

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/jonelcailo88)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:your-email@example.com)

</div>

---

### 👨‍💻 About Me

- 🎓 Currently pursuing a **Bachelor of Science in Information Technology**
- 🌱 Just starting my coding journey and learning the basics of programming and web development
- 💡 Practicing by building small projects and trying to understand how things work step by step
- 🤝 Always happy to learn from others and work on simple beginner-friendly projects
- ⚡ Fun fact: Still figuring out Git and GitHub, one commit at a time

---

### 🛠️ Tech Stack & Tools

**Languages**  
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)

**Databases & Tools**  
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat-square&logo=visual-studio-code&logoColor=white)

// Requirement 3: Let variable 1 & Requirement 3: Array (list)
let list = [3, 12, 5, 18, 7];
// Requirement 3: Let variable 2
let evenSum = 0;
// Requirement 3: Let variable 3
let oddSum = 0;

// Requirement 1: Loop 1
for (let i = 0; i < list.length; i++) {
  // Requirement 2: Conditional 1
  if (list[i] % 2 === 0) {
    evenSum += list[i];
  }
}

let k = 0;
// Requirement 1: Loop 2
while (k < list.length) {
  // Requirement 2: Conditional 2
  if (list[k] % 2 !== 0) {
    oddSum += list[k];
  }
  k++;
}

console.log(evenSum, oddSum);

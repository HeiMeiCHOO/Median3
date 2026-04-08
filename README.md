
---

### 💻 模拟考卷 (Le Sujet Simulé)

假设你下载并用 Netbeans 打开了 `index.html`，代码如下。
**请仔细阅读里面的注释（这就是你的考题），想想看你要怎么填！**

```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="utf-8">
    <title>Examen Médian LO07</title>
    <style>
        body { font-family: Arial, sans-serif; padding: 20px; }
        .erreur { border: 2px solid red; background-color: #ffe6e6; }
        
        /* 
           TODO 1 (CSS) : 
           Créez une classe CSS nommée '.succes'.
           Elle doit avoir une bordure verte (green) de 2px et un texte en gras (bold).
        */
        /* --- VOTRE CODE CSS ICI --- */
        
        
    </style>
</head>
<body>

    <h1>Gestion des tâches</h1>

    <form id="form-tache">
        <label for="nom-tache">Nouvelle tâche :</label>
        <input type="text" id="nom-tache" name="tache">
        
        <!-- 
           TODO 2 (HTML) : 
           Ajoutez un champ de saisie pour une "Date limite".
           Utilisez le type HTML5 approprié pour une date. 
           Donnez-lui l'ID "date-limite".
        -->
        <!-- --- VOTRE CODE HTML ICI --- -->
        

        <button type="submit" id="btn-ajouter">Ajouter</button>
    </form>

    <h2>Liste des tâches</h2>
    <ul id="ma-liste">
        <!-- Les tâches seront ajoutées ici par JavaScript -->
    </ul>

    <script>
        // TODO 3 (JS) : Faites en sorte que le code JavaScript suivant 
        // s'exécute UNIQUEMENT après le chargement complet du document (DOM).
        // --- VOTRE CODE JS ICI (début) ---

        
            const form = document.getElementById('form-tache');
            const inputTache = document.getElementById('nom-tache');
            const liste = document.getElementById('ma-liste');

            form.addEventListener('submit', function(event) {
                
                // TODO 4 (JS) : Empêchez le rechargement de la page lors de la soumission.
                // --- VOTRE CODE JS ICI ---
                

                // TODO 5 (JS) : Récupérez la valeur saisie dans 'inputTache' 
                // et supprimez les espaces au début et à la fin.
                // --- VOTRE CODE JS ICI ---
                let valeurTache = ;
                

                // TODO 6 (JS) : Validation
                // Si 'valeurTache' est vide, ajoutez la classe 'erreur' à l'input 'inputTache'.
                // Sinon (si c'est valide), enlevez la classe 'erreur' de l'input, 
                // et appelez la fonction ajouterTache(valeurTache) fournie ci-dessous.
                // --- VOTRE CODE JS ICI ---
                
                

            });

            // Fonction fournie par le professeur (Ne pas modifier)
            function ajouterTache(texte) {
                let li = document.createElement('li');
                li.textContent = texte;
                // TODO 7 (JS) : Ajoutez la classe 'succes' (que vous avez créée au TODO 1) à ce nouveau <li>.
                // --- VOTRE CODE JS ICI ---
                

                liste.appendChild(li);
                inputTache.value = ""; // on vide le champ
            }
        
        // --- VOTRE CODE JS ICI (fin du TODO 3) ---

    </script>
</body>
</html>
```

---

### 🔑 标准答案与解题思路 (Correction)

考场上，你只需要在对应的注释下方敲入以下代码：

**TODO 1 (CSS) : 写一个成功的样式类**
```css
        .succes {
            border: 2px solid green;
            font-weight: bold;
        }
```
*思路：考察基础 CSS 语法。*

**TODO 2 (HTML) : 添加一个 HTML5 日期输入框**
```html
        <label for="date-limite">Date limite :</label>
        <input type="date" id="date-limite" name="date_limite">
```
*思路：考察课件中的 `type="date"`。别忘了加上 `id`，这在考试中是好习惯，即便题目只要求了 ID，顺手加个 `name` 更完美。*

**TODO 3 (JS) : 等待 DOM 加载**
```javascript
        window.onload = function() { // (début)
        // ... 老师原有的代码 ...
        }; // (fin)
```
*思路：这是所有 JS 交互的基础，课件明确强调过。*

**TODO 4 (JS) : 阻止表单跳转**
```javascript
        event.preventDefault();
```
*思路：这是提交表单必写的一句代码，闭着眼睛也要敲出来。*

**TODO 5 (JS) : 获取值并去空格**
```javascript
        let valeurTache = inputTache.value.trim();
```
*思路：考察 `.value` 获取输入框内容，和 `.trim()` 字符串方法。*

**TODO 6 (JS) : 逻辑判断与类名修改**
```javascript
        if (valeurTache === "") { // 或者写 if (!valeurTache)
            inputTache.classList.add('erreur');
        } else {
            inputTache.classList.remove('erreur'); // 成功时清除红框
            ajouterTache(valeurTache); // 调用老师写好的函数
        }
```
*思路：考察 `classList.add/remove`，以及简单的条件判断。*

**TODO 7 (JS) : 给新元素加类名**
```javascript
        li.classList.add('succes');
```
*思路：在动态创建的元素被插入页面前，修改它的样式。*

---

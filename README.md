*HTML*
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Recipe Book App</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <header>
        <h1>Recipe Book App</h1>
    </header>
    <main>
        <section id="recipe-list">
            <!-- Recipe list will be rendered here -->
        </section>
        <section id="recipe-details">
            <!-- Recipe details will be rendered here -->
        </section>
    </main>
    <script src="script.js"></script>
</body>
</html>

CSS (in styles.css file)
body {
    font-family: Arial, sans-serif;
}

header {
    background-color: #f0f0f0;
    padding: 1em;
    text-align: center;
}

main {
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 2em;
}

#recipe-list {
    background-color: #f7f7f7;
    padding: 1em;
    border: 1px solid #ddd;
    margin-bottom: 1em;
}

#recipe-details {
    background-color: #f7f7f7;
    padding: 1em;
    border: 1px solid #ddd;
}

JavaScript (in script.js file)
// Sample recipe data
const recipes = [
    {
        id: 1,
        title: "Chicken Fajitas",
        ingredients: ["chicken breast", "bell peppers", "onions", "tortillas"],
        instructions: ["Cook chicken and vegetables in a pan.", "Serve with tortillas."]
    },
    {
        id: 2,
        title: "Vegetable Soup",
        ingredients: ["carrots", "potatoes", "onions", "celery"],
        instructions: ["Chop vegetables and sauté in a pot.", "Add broth and simmer until tender."]
    }
];

// Function to render recipe list
function renderRecipeList() {
    const recipeListElement = document.getElementById("recipe-list");
    recipeListElement.innerHTML = "";
    recipes.forEach(recipe => {
        const recipeElement = document.createElement("div");
        recipeElement.textContent = recipe.title;
        recipeElement.addEventListener("click", () => {
            renderRecipeDetails(recipe);
        });
        recipeListElement.appendChild(recipeElement);
    });
}

// Function to render recipe details
function renderRecipeDetails(recipe) {
    const recipeDetailsElement = document.getElementById("recipe-details");
    recipeDetailsElement.innerHTML = `
        <h2>${recipe.title}</h2>
        <h3>Ingredients:</h3>
        <ul>
            ${recipe.ingredients.map(ingredient => `<li>${ingredient}</li>`).join("")}
        </ul>
        <h3>Instructions:</h3>
        <ol>
            ${recipe.instructions.map(instruction => `<li>${instruction}</li>`).join("")}
        </ol>
    `;
}

// Render recipe list on page load
renderRecipeList();


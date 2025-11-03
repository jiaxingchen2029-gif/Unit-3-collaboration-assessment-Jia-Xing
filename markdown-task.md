Welcome to **TreeLife**,your guide about the beauty, diversity,and importance of trees around the world.

---

### About Us
At **TreeLife**, we're passionate about forest and green living.

Our mission is to:
- Educate people about the different types of trees.
- Promote sustainable forestry.
- Encourage reforestation projects.

> "The best time to plant a tree was 20 years ago. The second best time is now" <br>
-Chinese Proverb

---

### Featured Trees

#### Oak Tree
**Scientific Name**: *Quercus robur* <br>
Known for its strength and longevity, the oak is a symbol of endurance. <br>
![oak tree](https://treenewal.com/wp-content/uploads/2020/11/oak-tree-care.png)

---

#### Pine Tree
**Scientific Name**: *Pinus* <br>
Evergreen and aromatic, pine trees thrive in colder regions. <br>
![pine tree ](https://images.stockcake.com/public/1/4/1/14108624-4055-46d2-b736-3de12b21dec4_large/dense-pine-forest-stockcake.jpg)

---

### Tree Identification Tool 
You can use this simple **Javascript** function to identify a tree by its characteristics:
```
function identify_tree(leaf_shape, region){
    if (leaf_shape == "needle" && region == "cold"){
        return "Pine Tree"
    } else if ( leaf_shape == "broad" && region == "temperate){
        return "Oak Tree"
    } else {
        return "Unknown Tree"
    }
}
console, log(identify_tree("needle", "cold"))
```
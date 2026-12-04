// Seção 1: declaração da lista de compras
let buyList = [];

// Seção 2: função para adicionar itens
function addItem(item) {
    buyList.push(item);
    console.log(`${item} added to the grocery list.`);
}

// Seção 3: função para remover itens
function removeItem(item) {
    const index = buyList.indexOf(item);

    if (index !== -1) {
        buyList.splice(index, 1);
        console.log(`${item} removed from the grocery list.`);
    } else {
        console.log(`${item} is not in the grocery list.`);
    }
}

// Seção 4: função para exibir a lista
function viewList() {
    if (buyList.length === 0) {
        console.log("The grocery list is empty.");
    } else {
        console.log("Grocery List:");
        buyList.forEach((item, index) => {
            console.log(`${index + 1}. ${item}`);
        });
    }
}

// Seção 5: chamadas das funções (teste do programa)
viewList();
addItem("Milk");
addItem("Bread");
addItem("Eggs");
viewList();
removeItem("Bread");
viewList();
removeItem("Cheese");

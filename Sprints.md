# <h1>Sprint 1</h1>

### <h2>DESCARGAR CONTRATO</h2>

El contrato se Descarga en el siguiente link: https://github.com/near-examples/guest-book-examples

Este repositorio se descargará con la ayuda de git bash here  se abre la carpeta en donde se quiera descargar y listo

### <h2>CORRER CONTRATO</h2>
El siguiente contrato después de instalar los requerimientos que vienen en la parte del link:

### installs fnm (Fast Node Manager)
winget install Schniz.fnm
### download and install Node.js
fnm use --install-if-missing 20
### verifies the right Node.js version is in the environment
node -v # should print `v20.14.0`
### verifies the right NPM version is in the environment
npm -v # should print `10.7.0`


### Install nvm (https://github.com/nvm-sh/nvm?tab=readme-ov-file#installing-and-updating)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.bashrc

### Install node
nvm install node

### Install near-cli
npm install -g near-cli

### near-cli works!
near --help


![image](https://github.com/SistemasTecTlaxiaco/timshop3.0/assets/124282290/ae1cc2ef-7693-4afb-9f32-7fb56a26abce)



### <h2>PROBAR METODOS</h2>

Método de Agregar Mensaje

![image](https://github.com/SistemasTecTlaxiaco/timshop3.0/assets/124282290/1a763980-3db1-47c2-81af-b099985a4c10)


Método de Solicitar Mensaje

![image](https://github.com/SistemasTecTlaxiaco/timshop3.0/assets/124282290/f705fe71-e018-484c-947e-464f7a7d6677)


# Sprint 2

### <h2>DESARROLLO DE METODOS DENTRO DEL BACKEND</h2>

En esta parte se desarrollarán los modelos para la tienda timshop dentro del archivo model.ts

/*export const POINT_ONE = '100000000000000000000000';

export class PostedMessage {
  premium: boolean;
  sender: string;
  text: string;

  constructor({ premium, sender, text }: PostedMessage) {
    this.premium = premium;
    this.sender = sender;
    this.text = text;
  }
}
*/
export const POINT_ONE = '100000000000000000000000';

export class PostedMessage {
  premium: boolean;
  sender: string;
  text: string;

  constructor({ premium, sender, text }: { premium: boolean, sender: string, text: string }) {
    this.premium = premium;
    this.sender = sender;
    this.text = text;
  }
}

export class Product {
  premium: boolean;
  sender: string;
  id: string;
  name: string;
  price: number;
  constructor({premium, sender, id, name, price }: {premium: boolean, sender: string, id: string, name: string, price: number }) {
    this.premium = premium;
    this.sender = sender;
    this.id = id; 
    this.name = name;
    this.price = price;
  }
}

export class Produc {
  premium: boolean;
  sender: string;

  text: string;
 
  

  constructor({premium, sender, text }: {premium: boolean, sender: string, text: string}) {
    this.premium = premium;
    this.sender = sender;
    this.text = text; 
    
  }
}

export class Purchase {
  id: string;
  purchaser: string;
  product_id: string;
  quantity: number;

  constructor({ purchaser, product_id, quantity }: { purchaser: string, product_id: string, quantity: number }) {
    this.id = Math.random().toString(36).substring(7); // Genera un ID aleatorio
    this.purchaser = purchaser;
    this.product_id = product_id;
    this.quantity = quantity;
  }
}


En esta parte de desarrollaran los métodos para la venta y los productos dentro del archivo contract.ts

import { NearBindgen, near, call, view, Vector } from 'near-sdk-js'
import { POINT_ONE, PostedMessage, Produc, Product, Purchase} from './model'




@NearBindgen({})
class GuestBook {
  messages: Vector<PostedMessage> = new Vector<PostedMessage>("v-uid");
  messages2: Vector<PostedMessage> = new Vector<PostedMessage>("v-uid");
  products: Vector<Product> = new Vector<Product>("products-uid");
  purchases: Vector<Purchase> = new Vector<Purchase>("purchases-uid");


 
  @call({ payableFunction: true })
  // Public - Adds a new message.
  add_message({ text }: { text: string }) {
    // If the user attaches more than 0.1N the message is premium
    const premium = near.attachedDeposit() >= BigInt(POINT_ONE);
    const sender = near.predecessorAccountId();

    const message: PostedMessage = { premium, sender, text };
    this.messages.push(message);
  }





  @view({})
  // Returns an array of messages.
  get_messages({ from_index = 0, limit = 10 }: { from_index: number, limit: number }): PostedMessage[] {
    return this.messages.toArray().slice(from_index, from_index + limit);
  }

  @view({})
  total_messages(): number { return this.messages.length }
  
  @view({})
  s(): string { return "hello" }

  @call({ payableFunction: true })
  // Agrega una compra.
  add_purchase({ product_id, quantity }: { product_id: string, quantity: number }) {
    // Asume que la compra es válida y no hay control de inventario para este ejemplo.
    const purchaser = near.predecessorAccountId();
    const purchase: Purchase = {
      purchaser, product_id, quantity,
      id: ''
    };
    this.purchases.push(purchase);
  }

  @call({ payableFunction: true })
  // Agrega un producto nuevo.
  add_product({ id, name, price }: { id: string, name: string, price: number }) {

    if (near.attachedDeposit() < BigInt(POINT_ONE)) {
      throw new Error("Insufficient attached deposit. Minimum deposit is 0.1 NEAR.");
  }
      // Obtiene la cantidad de NEAR adjuntada a la transacción actual
      const premium = near.attachedDeposit() >= BigInt(POINT_ONE);
  
      // Obtiene el ID de cuenta del remitente de la transacción
      const sender = near.predecessorAccountId();
  
      // Asume que el producto es único por ID.
      const product: Product = { premium, sender, id, name, price };
  
      // Agrega el producto al vector de productos
      this.products.push(product);
  }
  


  // Elimina un producto.
  @call({ payableFunction: true })
  remove_product({ id }: { id: string }) {
    const productIndex = this.products.toArray().findIndex(p => p.id === id);
    if (productIndex !== -1) {
      this.products.swapRemove(productIndex);
    } else {
      throw new Error("Product not found");
    }
  }

  @call({ payableFunction: true })
  // Actualiza la información de un producto.
  update_product({ id, name, price }: { id: string, name: string, price: number }) {
    const index = this.products.toArray().findIndex(p => p.id === id);
    const premium = near.attachedDeposit() >= BigInt(POINT_ONE);
  
    // Obtiene el ID de cuenta del remitente de la transacción
    const sender = near.predecessorAccountId();
    if (index !== -1) {
     
      const updatedProduct: Product = {premium, sender, id, name, price };
      this.products.replace(index, updatedProduct);
    }
  }
  

  @call({ payableFunction: true })
  // Elimina una compra.
  remove_purchase({ purchase_id }: { purchase_id: string }) {
    const index = this.purchases.toArray().findIndex(p => p.id === purchase_id);
    if (index !== -1) {
      this.purchases.swapRemove(index);
    }
  }
  


}



@NearBindgen({})
class p {
 pro: Vector<Produc> = new Vector<Produc>("v-uid");

  @call({ payableFunction: true })
  // Public - Adds a new message.
  add_p({ text }: { text: string }) {
    // If the user attaches more than 0.1N the message is premium
    const premium = near.attachedDeposit() >= BigInt(POINT_ONE);
    const sender = near.predecessorAccountId();

    const message: Produc = { premium, sender, text };
    this.pro.push(message);
  }
}

Al final se vuelve a compilar el cobtrato con el comando npm run buil y se generan auntomaticamen te los metodos el el archivo guest_book.js 

### <h2>CORRER CONTRATO</h2>

# sprint 3

### desarrollo del frontend

### creacion de pruebas

### pruebas unitarias




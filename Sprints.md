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

<h3>En esta parte se desarrollarán los modelos para la tienda timshop dentro del archivo model.ts</h3>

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


<h3>En esta parte de desarrollaran los métodos para la venta y los productos dentro del archivo contract.ts</h3>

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

<h3>Al final se vuelve a compilar el cobtrato con el comando npm run buil y se generan auntomaticamen te los metodos el el archivo guest_book.js</h3> 

### <h2>CORRER CONTRATO</h2>

En este apartado se corre el contrato y te genera los métodos anteriormente realizados 

![image](https://github.com/SistemasTecTlaxiaco/timshop3.0/assets/124282290/35978465-6a17-4719-b4ab-9d9e299e5c12)

Después de Correr el contrato en el archivo guest_book.js se generan los métodos como se muestran a continuación

function _applyDecoratedDescriptor(i, e, r, n, l) {
  var a = {};
  return Object.keys(n).forEach(function (i) {
    a[i] = n[i];
  }), a.enumerable = !!a.enumerable, a.configurable = !!a.configurable, ("value" in a || a.initializer) && (a.writable = !0), a = r.slice().reverse().reduce(function (r, n) {
    return n(i, e, r) || r;
  }, a), l && void 0 !== a.initializer && (a.value = a.initializer ? a.initializer.call(l) : void 0, a.initializer = void 0), void 0 === a.initializer && (Object.defineProperty(i, e, a), a = null), a;
}

// make PromiseIndex a nominal typing
var PromiseIndexBrand;
(function (PromiseIndexBrand) {
  PromiseIndexBrand[PromiseIndexBrand["_"] = -1] = "_";
})(PromiseIndexBrand || (PromiseIndexBrand = {}));
const TYPE_KEY = "typeInfo";
var TypeBrand;
(function (TypeBrand) {
  TypeBrand["BIGINT"] = "bigint";
  TypeBrand["DATE"] = "date";
})(TypeBrand || (TypeBrand = {}));
const ERR_INCONSISTENT_STATE = "The collection is an inconsistent state. Did previous smart contract execution terminate unexpectedly?";
const ERR_INDEX_OUT_OF_BOUNDS = "Index out of bounds";
/**
 * Asserts that the expression passed to the function is truthy, otherwise throws a new Error with the provided message.
 *
 * @param expression - The expression to be asserted.
 * @param message - The error message to be printed.
 */
function assert(expression, message) {
  if (!expression) {
    throw new Error("assertion failed: " + message);
  }
}
function getValueWithOptions(value, options = {
  deserializer: deserialize
}) {
  if (value === null) {
    return options?.defaultValue ?? null;
  }
  const deserialized = deserialize(value);
  if (deserialized === undefined || deserialized === null) {
    return options?.defaultValue ?? null;
  }
  if (options?.reconstructor) {
    return options.reconstructor(deserialized);
  }
  return deserialized;
}
function serializeValueWithOptions(value, {
  serializer
} = {
  serializer: serialize
}) {
  return serializer(value);
}
function serialize(valueToSerialize) {
  return encode(JSON.stringify(valueToSerialize, function (key, value) {
    if (typeof value === "bigint") {
      return {
        value: value.toString(),
        [TYPE_KEY]: TypeBrand.BIGINT
      };
    }
    if (typeof this[key] === "object" && this[key] !== null && this[key] instanceof Date) {
      return {
        value: this[key].toISOString(),
        [TYPE_KEY]: TypeBrand.DATE
      };
    }
    return value;
  }));
}
function deserialize(valueToDeserialize) {
  return JSON.parse(decode(valueToDeserialize), (_, value) => {
    if (value !== null && typeof value === "object" && Object.keys(value).length === 2 && Object.keys(value).every(key => ["value", TYPE_KEY].includes(key))) {
      switch (value[TYPE_KEY]) {
        case TypeBrand.BIGINT:
          return BigInt(value["value"]);
        case TypeBrand.DATE:
          return new Date(value["value"]);
      }
    }
    return value;
  });
}
/**
 * Convert a string to Uint8Array, each character must have a char code between 0-255.
 * @param s - string that with only Latin1 character to convert
 * @returns result Uint8Array
 */
function bytes(s) {
  return env.latin1_string_to_uint8array(s);
}
/**
 * Convert a Uint8Array to string, each uint8 to the single character of that char code
 * @param a - Uint8Array to convert
 * @returns result string
 */
function str(a) {
  return env.uint8array_to_latin1_string(a);
}
/**
 * Encode the string to Uint8Array with UTF-8 encoding
 * @param s - String to encode
 * @returns result Uint8Array
 */
function encode(s) {
  return env.utf8_string_to_uint8array(s);
}
/**
 * Decode the Uint8Array to string in UTF-8 encoding
 * @param a - array to decode
 * @returns result string
 */
function decode(a) {
  return env.uint8array_to_utf8_string(a);
}

var CurveType;
(function (CurveType) {
  CurveType[CurveType["ED25519"] = 0] = "ED25519";
  CurveType[CurveType["SECP256K1"] = 1] = "SECP256K1";
})(CurveType || (CurveType = {}));
var DataLength;
(function (DataLength) {
  DataLength[DataLength["ED25519"] = 32] = "ED25519";
  DataLength[DataLength["SECP256K1"] = 64] = "SECP256K1";
})(DataLength || (DataLength = {}));

/**
 * A Promise result in near can be one of:
 * - NotReady = 0 - the promise you are specifying is still not ready, not yet failed nor successful.
 * - Successful = 1 - the promise has been successfully executed and you can retrieve the resulting value.
 * - Failed = 2 - the promise execution has failed.
 */
var PromiseResult;
(function (PromiseResult) {
  PromiseResult[PromiseResult["NotReady"] = 0] = "NotReady";
  PromiseResult[PromiseResult["Successful"] = 1] = "Successful";
  PromiseResult[PromiseResult["Failed"] = 2] = "Failed";
})(PromiseResult || (PromiseResult = {}));
/**
 * A promise error can either be due to the promise failing or not yet being ready.
 */
var PromiseError;
(function (PromiseError) {
  PromiseError[PromiseError["Failed"] = 0] = "Failed";
  PromiseError[PromiseError["NotReady"] = 1] = "NotReady";
})(PromiseError || (PromiseError = {}));

const U64_MAX = 2n ** 64n - 1n;
const EVICTED_REGISTER = U64_MAX - 1n;
/**
 * Returns the account ID of the account that called the function.
 * Can only be called in a call or initialize function.
 */
function predecessorAccountId() {
  env.predecessor_account_id(0);
  return str(env.read_register(0));
}
/**
 * Returns the account ID of the current contract - the contract that is being executed.
 */
function currentAccountId() {
  env.current_account_id(0);
  return str(env.read_register(0));
}
/**
 * Returns the amount of NEAR attached to this function call.
 * Can only be called in payable functions.
 */
function attachedDeposit() {
  return env.attached_deposit();
}
/**
 * Reads the value from NEAR storage that is stored under the provided key.
 *
 * @param key - The key to read from storage.
 */
function storageReadRaw(key) {
  const returnValue = env.storage_read(key, 0);
  if (returnValue !== 1n) {
    return null;
  }
  return env.read_register(0);
}
/**
 * Get the last written or removed value from NEAR storage.
 */
function storageGetEvictedRaw() {
  return env.read_register(EVICTED_REGISTER);
}
/**
 * Writes the provided bytes to NEAR storage under the provided key.
 *
 * @param key - The key under which to store the value.
 * @param value - The value to store.
 */
function storageWriteRaw(key, value) {
  return env.storage_write(key, value, EVICTED_REGISTER) === 1n;
}
/**
 * Removes the value of the provided key from NEAR storage.
 *
 * @param key - The key to be removed.
 */
function storageRemoveRaw(key) {
  return env.storage_remove(key, EVICTED_REGISTER) === 1n;
}
/**
 * Returns the arguments passed to the current smart contract call.
 */
function inputRaw() {
  env.input(0);
  return env.read_register(0);
}
/**
 * Returns the arguments passed to the current smart contract call as utf-8 string.
 */
function input() {
  return decode(inputRaw());
}

function indexToKey(prefix, index) {
  const data = new Uint32Array([index]);
  const array = new Uint8Array(data.buffer);
  const key = str(array);
  return prefix + key;
}
/**
 * An iterable implementation of vector that stores its content on the trie.
 * Uses the following map: index -> element
 */
class Vector {
  /**
   * @param prefix - The byte prefix to use when storing elements inside this collection.
   * @param length - The initial length of the collection. By default 0.
   */
  constructor(prefix, length = 0) {
    this.prefix = prefix;
    this.length = length;
  }
  /**
   * Checks whether the collection is empty.
   */
  isEmpty() {
    return this.length === 0;
  }
  /**
   * Get the data stored at the provided index.
   *
   * @param index - The index at which to look for the data.
   * @param options - Options for retrieving the data.
   */
  get(index, options) {
    if (index >= this.length) {
      return options?.defaultValue ?? null;
    }
    const storageKey = indexToKey(this.prefix, index);
    const value = storageReadRaw(bytes(storageKey));
    return getValueWithOptions(value, options);
  }
  /**
   * Removes an element from the vector and returns it in serialized form.
   * The removed element is replaced by the last element of the vector.
   * Does not preserve ordering, but is `O(1)`.
   *
   * @param index - The index at which to remove the element.
   * @param options - Options for retrieving and storing the data.
   */
  swapRemove(index, options) {
    assert(index < this.length, ERR_INDEX_OUT_OF_BOUNDS);
    if (index + 1 === this.length) {
      return this.pop(options);
    }
    const key = indexToKey(this.prefix, index);
    const last = this.pop(options);
    assert(storageWriteRaw(bytes(key), serializeValueWithOptions(last, options)), ERR_INCONSISTENT_STATE);
    const value = storageGetEvictedRaw();
    return getValueWithOptions(value, options);
  }
  /**
   * Adds data to the collection.
   *
   * @param element - The data to store.
   * @param options - Options for storing the data.
   */
  push(element, options) {
    const key = indexToKey(this.prefix, this.length);
    this.length += 1;
    storageWriteRaw(bytes(key), serializeValueWithOptions(element, options));
  }
  /**
   * Removes and retrieves the element with the highest index.
   *
   * @param options - Options for retrieving the data.
   */
  pop(options) {
    if (this.isEmpty()) {
      return options?.defaultValue ?? null;
    }
    const lastIndex = this.length - 1;
    const lastKey = indexToKey(this.prefix, lastIndex);
    this.length -= 1;
    assert(storageRemoveRaw(bytes(lastKey)), ERR_INCONSISTENT_STATE);
    const value = storageGetEvictedRaw();
    return getValueWithOptions(value, options);
  }
  /**
   * Replaces the data stored at the provided index with the provided data and returns the previously stored data.
   *
   * @param index - The index at which to replace the data.
   * @param element - The data to replace with.
   * @param options - Options for retrieving and storing the data.
   */
  replace(index, element, options) {
    assert(index < this.length, ERR_INDEX_OUT_OF_BOUNDS);
    const key = indexToKey(this.prefix, index);
    assert(storageWriteRaw(bytes(key), serializeValueWithOptions(element, options)), ERR_INCONSISTENT_STATE);
    const value = storageGetEvictedRaw();
    return getValueWithOptions(value, options);
  }
  /**
   * Extends the current collection with the passed in array of elements.
   *
   * @param elements - The elements to extend the collection with.
   */
  extend(elements) {
    for (const element of elements) {
      this.push(element);
    }
  }
  [Symbol.iterator]() {
    return new VectorIterator(this);
  }
  /**
   * Create a iterator on top of the default collection iterator using custom options.
   *
   * @param options - Options for retrieving and storing the data.
   */
  createIteratorWithOptions(options) {
    return {
      [Symbol.iterator]: () => new VectorIterator(this, options)
    };
  }
  /**
   * Return a JavaScript array of the data stored within the collection.
   *
   * @param options - Options for retrieving and storing the data.
   */
  toArray(options) {
    const array = [];
    const iterator = options ? this.createIteratorWithOptions(options) : this;
    for (const value of iterator) {
      array.push(value);
    }
    return array;
  }
  /**
   * Remove all of the elements stored within the collection.
   */
  clear() {
    for (let index = 0; index < this.length; index++) {
      const key = indexToKey(this.prefix, index);
      storageRemoveRaw(bytes(key));
    }
    this.length = 0;
  }
  /**
   * Serialize the collection.
   *
   * @param options - Options for storing the data.
   */
  serialize(options) {
    return serializeValueWithOptions(this, options);
  }
  /**
   * Converts the deserialized data from storage to a JavaScript instance of the collection.
   *
   * @param data - The deserialized data to create an instance from.
   */
  static reconstruct(data) {
    const vector = new Vector(data.prefix, data.length);
    return vector;
  }
}
/**
 * An iterator for the Vector collection.
 */
class VectorIterator {
  /**
   * @param vector - The vector collection to create an iterator for.
   * @param options - Options for retrieving and storing data.
   */
  constructor(vector, options) {
    this.vector = vector;
    this.options = options;
    this.current = 0;
  }
  next() {
    if (this.current >= this.vector.length) {
      return {
        value: null,
        done: true
      };
    }
    const value = this.vector.get(this.current, this.options);
    this.current += 1;
    return {
      value,
      done: false
    };
  }
}

/**
 * Tells the SDK to expose this function as a view function.
 *
 * @param _empty - An empty object.
 */
function view(_empty) {
  // eslint-disable-next-line @typescript-eslint/no-explicit-any
  return function (_target, _key, _descriptor
  // eslint-disable-next-line @typescript-eslint/no-empty-function
  ) {};
}
function call({
  privateFunction = false,
  payableFunction = false
}) {
  // eslint-disable-next-line @typescript-eslint/no-explicit-any
  return function (_target, _key, descriptor) {
    const originalMethod = descriptor.value;
    // eslint-disable-next-line @typescript-eslint/ban-ts-comment
    // @ts-ignore
    descriptor.value = function (...args) {
      if (privateFunction && predecessorAccountId() !== currentAccountId()) {
        throw new Error("Function is private");
      }
      if (!payableFunction && attachedDeposit() > 0n) {
        throw new Error("Function is not payable");
      }
      return originalMethod.apply(this, args);
    };
  };
}
function NearBindgen({
  requireInit = false,
  serializer = serialize,
  deserializer = deserialize
}) {
  // eslint-disable-next-line @typescript-eslint/no-explicit-any
  return target => {
    return class extends target {
      static _create() {
        return new target();
      }
      static _getState() {
        const rawState = storageReadRaw(bytes("STATE"));
        return rawState ? this._deserialize(rawState) : null;
      }
      static _saveToStorage(objectToSave) {
        storageWriteRaw(bytes("STATE"), this._serialize(objectToSave));
      }
      static _getArgs() {
        return JSON.parse(input() || "{}");
      }
      static _serialize(value, forReturn = false) {
        if (forReturn) {
          return encode(JSON.stringify(value, (_, value) => typeof value === "bigint" ? `${value}` : value));
        }
        return serializer(value);
      }
      static _deserialize(value) {
        return deserializer(value);
      }
      static _reconstruct(classObject, plainObject) {
        for (const item in classObject) {
          const reconstructor = classObject[item].constructor?.reconstruct;
          classObject[item] = reconstructor ? reconstructor(plainObject[item]) : plainObject[item];
        }
        return classObject;
      }
      static _requireInit() {
        return requireInit;
      }
    };
  };
}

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
const POINT_ONE = '100000000000000000000000';

var _dec, _dec2, _dec3, _dec4, _dec5, _dec6, _dec7, _dec8, _dec9, _dec10, _class, _class2, _dec11, _dec12, _class3, _class4;
let GuestBook = (_dec = NearBindgen({}), _dec2 = call({
  payableFunction: true
}), _dec3 = view(), _dec4 = view(), _dec5 = view(), _dec6 = call({
  payableFunction: true
}), _dec7 = call({
  payableFunction: true
}), _dec8 = call({
  payableFunction: true
}), _dec9 = call({
  payableFunction: true
}), _dec10 = call({
  payableFunction: true
}), _dec(_class = (_class2 = class GuestBook {
  messages = new Vector("v-uid");
  messages2 = new Vector("v-uid");
  products = new Vector("products-uid");
  purchases = new Vector("purchases-uid");
  // Public - Adds a new message.
  add_message({
    text
  }) {
    // If the user attaches more than 0.1N the message is premium
    const premium = attachedDeposit() >= BigInt(POINT_ONE);
    const sender = predecessorAccountId();
    const message = {
      premium,
      sender,
      text
    };
    this.messages.push(message);
  }
  // Returns an array of messages.
  get_messages({
    from_index = 0,
    limit = 10
  }) {
    return this.messages.toArray().slice(from_index, from_index + limit);
  }
  total_messages() {
    return this.messages.length;
  }
  s() {
    return "hello";
  }
  // Agrega una compra.
  add_purchase({
    product_id,
    quantity
  }) {
    // Asume que la compra es válida y no hay control de inventario para este ejemplo.
    const purchaser = predecessorAccountId();
    const purchase = {
      purchaser,
      product_id,
      quantity,
      id: ''
    };
    this.purchases.push(purchase);
  }
  // Agrega un producto nuevo.
  add_product({
    id,
    name,
    price
  }) {
    if (attachedDeposit() < BigInt(POINT_ONE)) {
      throw new Error("Insufficient attached deposit. Minimum deposit is 0.1 NEAR.");
    }
    // Obtiene la cantidad de NEAR adjuntada a la transacción actual
    const premium = attachedDeposit() >= BigInt(POINT_ONE);

    // Obtiene el ID de cuenta del remitente de la transacción
    const sender = predecessorAccountId();

    // Asume que el producto es único por ID.
    const product = {
      premium,
      sender,
      id,
      name,
      price
    };

    // Agrega el producto al vector de productos
    this.products.push(product);
  }

  // Elimina un producto.
  remove_product({
    id
  }) {
    const productIndex = this.products.toArray().findIndex(p => p.id === id);
    if (productIndex !== -1) {
      this.products.swapRemove(productIndex);
    } else {
      throw new Error("Product not found");
    }
  }
  // Actualiza la información de un producto.
  update_product({
    id,
    name,
    price
  }) {
    const index = this.products.toArray().findIndex(p => p.id === id);
    const premium = attachedDeposit() >= BigInt(POINT_ONE);

    // Obtiene el ID de cuenta del remitente de la transacción
    const sender = predecessorAccountId();
    if (index !== -1) {
      const updatedProduct = {
        premium,
        sender,
        id,
        name,
        price
      };
      this.products.replace(index, updatedProduct);
    }
  }
  // Elimina una compra.
  remove_purchase({
    purchase_id
  }) {
    const index = this.purchases.toArray().findIndex(p => p.id === purchase_id);
    if (index !== -1) {
      this.purchases.swapRemove(index);
    }
  }
}, (_applyDecoratedDescriptor(_class2.prototype, "add_message", [_dec2], Object.getOwnPropertyDescriptor(_class2.prototype, "add_message"), _class2.prototype), _applyDecoratedDescriptor(_class2.prototype, "get_messages", [_dec3], Object.getOwnPropertyDescriptor(_class2.prototype, "get_messages"), _class2.prototype), _applyDecoratedDescriptor(_class2.prototype, "total_messages", [_dec4], Object.getOwnPropertyDescriptor(_class2.prototype, "total_messages"), _class2.prototype), _applyDecoratedDescriptor(_class2.prototype, "s", [_dec5], Object.getOwnPropertyDescriptor(_class2.prototype, "s"), _class2.prototype), _applyDecoratedDescriptor(_class2.prototype, "add_purchase", [_dec6], Object.getOwnPropertyDescriptor(_class2.prototype, "add_purchase"), _class2.prototype), _applyDecoratedDescriptor(_class2.prototype, "add_product", [_dec7], Object.getOwnPropertyDescriptor(_class2.prototype, "add_product"), _class2.prototype), _applyDecoratedDescriptor(_class2.prototype, "remove_product", [_dec8], Object.getOwnPropertyDescriptor(_class2.prototype, "remove_product"), _class2.prototype), _applyDecoratedDescriptor(_class2.prototype, "update_product", [_dec9], Object.getOwnPropertyDescriptor(_class2.prototype, "update_product"), _class2.prototype), _applyDecoratedDescriptor(_class2.prototype, "remove_purchase", [_dec10], Object.getOwnPropertyDescriptor(_class2.prototype, "remove_purchase"), _class2.prototype)), _class2)) || _class);
function remove_purchase() {
  const _state = GuestBook._getState();
  if (!_state && GuestBook._requireInit()) {
    throw new Error("Contract must be initialized");
  }
  const _contract = GuestBook._create();
  if (_state) {
    GuestBook._reconstruct(_contract, _state);
  }
  const _args = GuestBook._getArgs();
  const _result = _contract.remove_purchase(_args);
  GuestBook._saveToStorage(_contract);
  if (_result !== undefined) if (_result && _result.constructor && _result.constructor.name === "NearPromise") _result.onReturn();else env.value_return(GuestBook._serialize(_result, true));
}
function update_product() {
  const _state = GuestBook._getState();
  if (!_state && GuestBook._requireInit()) {
    throw new Error("Contract must be initialized");
  }
  const _contract = GuestBook._create();
  if (_state) {
    GuestBook._reconstruct(_contract, _state);
  }
  const _args = GuestBook._getArgs();
  const _result = _contract.update_product(_args);
  GuestBook._saveToStorage(_contract);
  if (_result !== undefined) if (_result && _result.constructor && _result.constructor.name === "NearPromise") _result.onReturn();else env.value_return(GuestBook._serialize(_result, true));
}
function remove_product() {
  const _state = GuestBook._getState();
  if (!_state && GuestBook._requireInit()) {
    throw new Error("Contract must be initialized");
  }
  const _contract = GuestBook._create();
  if (_state) {
    GuestBook._reconstruct(_contract, _state);
  }
  const _args = GuestBook._getArgs();
  const _result = _contract.remove_product(_args);
  GuestBook._saveToStorage(_contract);
  if (_result !== undefined) if (_result && _result.constructor && _result.constructor.name === "NearPromise") _result.onReturn();else env.value_return(GuestBook._serialize(_result, true));
}
function add_product() {
  const _state = GuestBook._getState();
  if (!_state && GuestBook._requireInit()) {
    throw new Error("Contract must be initialized");
  }
  const _contract = GuestBook._create();
  if (_state) {
    GuestBook._reconstruct(_contract, _state);
  }
  const _args = GuestBook._getArgs();
  const _result = _contract.add_product(_args);
  GuestBook._saveToStorage(_contract);
  if (_result !== undefined) if (_result && _result.constructor && _result.constructor.name === "NearPromise") _result.onReturn();else env.value_return(GuestBook._serialize(_result, true));
}
function add_purchase() {
  const _state = GuestBook._getState();
  if (!_state && GuestBook._requireInit()) {
    throw new Error("Contract must be initialized");
  }
  const _contract = GuestBook._create();
  if (_state) {
    GuestBook._reconstruct(_contract, _state);
  }
  const _args = GuestBook._getArgs();
  const _result = _contract.add_purchase(_args);
  GuestBook._saveToStorage(_contract);
  if (_result !== undefined) if (_result && _result.constructor && _result.constructor.name === "NearPromise") _result.onReturn();else env.value_return(GuestBook._serialize(_result, true));
}
function s() {
  const _state = GuestBook._getState();
  if (!_state && GuestBook._requireInit()) {
    throw new Error("Contract must be initialized");
  }
  const _contract = GuestBook._create();
  if (_state) {
    GuestBook._reconstruct(_contract, _state);
  }
  const _args = GuestBook._getArgs();
  const _result = _contract.s(_args);
  if (_result !== undefined) if (_result && _result.constructor && _result.constructor.name === "NearPromise") _result.onReturn();else env.value_return(GuestBook._serialize(_result, true));
}
function total_messages() {
  const _state = GuestBook._getState();
  if (!_state && GuestBook._requireInit()) {
    throw new Error("Contract must be initialized");
  }
  const _contract = GuestBook._create();
  if (_state) {
    GuestBook._reconstruct(_contract, _state);
  }
  const _args = GuestBook._getArgs();
  const _result = _contract.total_messages(_args);
  if (_result !== undefined) if (_result && _result.constructor && _result.constructor.name === "NearPromise") _result.onReturn();else env.value_return(GuestBook._serialize(_result, true));
}
function get_messages() {
  const _state = GuestBook._getState();
  if (!_state && GuestBook._requireInit()) {
    throw new Error("Contract must be initialized");
  }
  const _contract = GuestBook._create();
  if (_state) {
    GuestBook._reconstruct(_contract, _state);
  }
  const _args = GuestBook._getArgs();
  const _result = _contract.get_messages(_args);
  if (_result !== undefined) if (_result && _result.constructor && _result.constructor.name === "NearPromise") _result.onReturn();else env.value_return(GuestBook._serialize(_result, true));
}
function add_message() {
  const _state = GuestBook._getState();
  if (!_state && GuestBook._requireInit()) {
    throw new Error("Contract must be initialized");
  }
  const _contract = GuestBook._create();
  if (_state) {
    GuestBook._reconstruct(_contract, _state);
  }
  const _args = GuestBook._getArgs();
  const _result = _contract.add_message(_args);
  GuestBook._saveToStorage(_contract);
  if (_result !== undefined) if (_result && _result.constructor && _result.constructor.name === "NearPromise") _result.onReturn();else env.value_return(GuestBook._serialize(_result, true));
}
let p = (_dec11 = NearBindgen({}), _dec12 = call({
  payableFunction: true
}), _dec11(_class3 = (_class4 = class p {
  pro = new Vector("v-uid");
  // Public - Adds a new message.
  add_p({
    text
  }) {
    // If the user attaches more than 0.1N the message is premium
    const premium = attachedDeposit() >= BigInt(POINT_ONE);
    const sender = predecessorAccountId();
    const message = {
      premium,
      sender,
      text
    };
    this.pro.push(message);
  }
}, (_applyDecoratedDescriptor(_class4.prototype, "add_p", [_dec12], Object.getOwnPropertyDescriptor(_class4.prototype, "add_p"), _class4.prototype)), _class4)) || _class3);
function add_p() {
  const _state = p._getState();
  if (!_state && p._requireInit()) {
    throw new Error("Contract must be initialized");
  }
  const _contract = p._create();
  if (_state) {
    p._reconstruct(_contract, _state);
  }
  const _args = p._getArgs();
  const _result = _contract.add_p(_args);
  p._saveToStorage(_contract);
  if (_result !== undefined) if (_result && _result.constructor && _result.constructor.name === "NearPromise") _result.onReturn();else env.value_return(p._serialize(_result, true));
}

export { add_message, add_p, add_product, add_purchase, get_messages, remove_product, remove_purchase, s, total_messages, update_product };
//# sourceMappingURL=guest_book.js.map




# sprint 3

### <h2>CREACION DEL FRONTEND</h2>

En este apartado se presenta el código que se utilizó en el desarrollo del frontend el cual es el siguiente

Archivo index.html

<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tienda de Artesanías</title>
    <link rel="stylesheet" href="styles.css">
    <style>
body {
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 0;
}

.container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 20px;
}

/* Estilos del encabezado */
header {
    background-color: #f8f8f8;
    padding: 20px 0;
}

header h1 {
    margin: 0;
    font-size: 24px;
    color: #333;
    display: inline-block;
}

nav ul {
    list-style-type: none;
    padding: 0;
    margin: 0;
}

nav ul li {
    display: inline;
    margin-right: 20px;
}

nav ul li a {
    text-decoration: none;
    color: #666;
}

/* Estilos de la sección destacada */
#featured {
    padding: 40px 0;
}

#featured h2 {
    font-size: 28px;
    margin-bottom: 20px;
    color: #333;
}

/* Estilos de la sección de categorías */
#categories {
    padding: 40px 0;
}

#categories h2 {
    font-size: 28px;
    margin-bottom: 20px;
    color: #333;
}

/* Estilos del footer */
footer {
    background-color: #333;
    color: #fff;
    padding: 20px 0;
    text-align: center;
}

footer p {
    margin: 0;
}

/* Estilos del formulario de suscripción */
footer form {
    margin-top: 10px;
}

footer input[type="email"] {
    padding: 10px;
    width: 200px;
}

footer input[type="submit"] {
    padding: 10px 20px;
    background-color: #666;
    border: none;
    color: #fff;
    cursor: pointer;
    transition: background-color 0.3s;
}

footer input[type="submit"]:hover {
    background-color: #555;
}

    </style>
</head>
<body>
    <!-- Encabezado -->
    <header>
        <div class="container">
            <h1>Tienda de Artesanías</h1>
            <nav>
                <ul>
                    <li><a href="#">Inicio</a></li>
                    <li><a href="productos.html">Productos</a></li>
                    <li><a href="ventas.html">Ventas</a></li>
                    <li><a href="#">Contacto</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- Sección Destacada -->
    <section id="featured">
        <div class="container">
            <h2>Productos Destacados</h2>
            <!-- Aquí irían los productos destacados -->
        </div>
    </section>

    <!-- Sección de Categorías -->
    <section id="categories">
        <div class="container">
            <h2>Categorías</h2>
            <!-- Aquí irían las imágenes de las categorías -->
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <p>Suscríbete para recibir ofertas especiales</p>
            <!-- Aquí iría el formulario de suscripción -->
        </div>
    </footer>
</body>
</html>



Archivo productos.html

<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Productos - Tienda de Artesanías</title>
    <link rel="stylesheet" href="styles.css">
    <style>
/* Estilos de la sección de productos */
#products {
    padding: 40px 0;
}

#products h2 {
    font-size: 28px;
    margin-bottom: 20px;
    color: #333;
}

.product {
    display: inline-block;
    width: calc(33% - 20px);
    margin-right: 20px;
    margin-bottom: 40px;
    vertical-align: top;
}

.product img {
    width: 100%;
    height: auto;
    border-radius: 5px;
}

.product h3 {
    font-size: 20px;
    margin: 10px 0;
    color: #333;
}

.product p {
    color: #666;
}

.product .price {
    font-weight: bold;
    color: #333;
}

.product button {
    padding: 10px 20px;
    background-color: #666;
    border: none;
    color: #fff;
    cursor: pointer;
    transition: background-color 0.3s;
}

.product button:hover {
    background-color: #555;
}
/* Estilos generales */
body {
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 0;
}

.container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 20px;
}

/* Estilos del encabezado */
header {
    background-color: #f8f8f8;
    padding: 20px 0;
}

header h1 {
    margin: 0;
    font-size: 24px;
    color: #333;
    display: inline-block;
}

nav ul {
    list-style-type: none;
    padding: 0;
    margin: 0;
}

nav ul li {
    display: inline;
    margin-right: 20px;
}

nav ul li a {
    text-decoration: none;
    color: #666;
}

/* Estilos de la sección destacada */
#featured {
    padding: 40px 0;
}

#featured h2 {
    font-size: 28px;
    margin-bottom: 20px;
    color: #333;
}

/* Estilos de la sección de categorías */
#categories {
    padding: 40px 0;
}

#categories h2 {
    font-size: 28px;
    margin-bottom: 20px;
    color: #333;
}

/* Estilos del footer */
footer {
    background-color: #333;
    color: #fff;
    padding: 20px 0;
    text-align: center;
}

footer p {
    margin: 0;
}

/* Estilos del formulario de suscripción */
footer form {
    margin-top: 10px;
}

footer input[type="email"] {
    padding: 10px;
    width: 200px;
}

footer input[type="submit"] {
    padding: 10px 20px;
    background-color: #666;
    border: none;
    color: #fff;
    cursor: pointer;
    transition: background-color 0.3s;
}

footer input[type="submit"]:hover {
    background-color: #555;
}


    </style>
</head>
<body>
    <!-- Encabezado -->
    <header>
        <div class="container">
            <h1>Tienda de Artesanías</h1>
            <nav>
                <ul>
                    <li><a href="index.html">Inicio</a></li>
                    <li><a href="#">Productos</a></li>
                    <li><a href="ventas.html">Ventas</a></li>
                    <li><a href="#">Contacto</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- Sección de Productos -->
    <section id="products">
        <div class="container">
            <h2>Productos</h2>
            <div class="product">
                <img src="Arte.png" alt="Producto 1">
                <h3>Alebrije</h3>
                <p>Alebrije de Pantera </p>
                <span class="price">$200.00 NEARS</span>
                <BR>
                <button>Agregar al carrito</button>
            </div>
           <div class="product">
                <img src="Ar.png" alt="Producto 1">
                <h3>Canastas de Palma</h3>
                <p>Productos de Palma(Canastos) </p>
                <span class="price">$200.00 NEARS</span>
                <BR>
                <button>Agregar al carrito</button>
            </div>
            <div class="product">
                <img src="Artes.png" alt="Producto 1">
                <h3>Textiles Bordaos</h3>
                <p>Productos bordados a mano con una tela especial </p>
                <span class="price">$200.00 NEARS</span>
                <BR>
                <button>Agregar al carrito</button>
            </div>
            <!-- Repite este bloque para más productos -->
        </div>
    </section>

    <section id="products">
        <div class="container">
            <div class="product">
                <img src="Art.png" alt="Producto 1">
                <h3>Artesanias de Barro</h3>
                <p>Productos de Ceramica, elaboradas a base de barro y pintadas artesanalmente </p>
                <span class="price">$200.00 NEARS</span>
                <BR>
                <button>Agregar al carrito</button>
            </div>
            <!-- Repite este bloque para más productos -->
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <p>Suscríbete para recibir ofertas especiales</p>
            <!-- Aquí iría el formulario de suscripción -->
        </div>
    </footer>
</body>
</html>


Archivo ventas.html


<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ventas - Tienda de Artesanías</title>
    <link rel="stylesheet" href="styles.css">
    <style>
/* Estilos generales */
body {
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 0;
}

.container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 20px;
}

/* Estilos del encabezado */
header {
    background-color: #f8f8f8;
    padding: 20px 0;
}

header h1 {
    margin: 0;
    font-size: 24px;
    color: #333;
    display: inline-block;
}

nav ul {
    list-style-type: none;
    padding: 0;
    margin: 0;
}

nav ul li {
    display: inline;
    margin-right: 20px;
}

nav ul li a {
    text-decoration: none;
    color: #666;
}

/* Estilos de la sección destacada */
#featured {
    padding: 40px 0;
}

#featured h2 {
    font-size: 28px;
    margin-bottom: 20px;
    color: #333;
}

/* Estilos de la sección de categorías */
#categories {
    padding: 40px 0;
}

#categories h2 {
    font-size: 28px;
    margin-bottom: 20px;
    color: #333;
}

/* Estilos del footer */
footer {
    background-color: #333;
    color: #fff;
    padding: 20px 0;
    text-align: center;
}

footer p {
    margin: 0;
}

/* Estilos del formulario de suscripción */
footer form {
    margin-top: 10px;
}

footer input[type="email"] {
    padding: 10px;
    width: 200px;
}

footer input[type="submit"] {
    padding: 10px 20px;
    background-color: #666;
    border: none;
    color: #fff;
    cursor: pointer;
    transition: background-color 0.3s;
}

footer input[type="submit"]:hover {
    background-color: #555;
}

/* Estilos de la sección de ventas */
#sales {
    padding: 40px 0;
}

#sales h2 {
    font-size: 28px;
    margin-bottom: 20px;
    color: #333;
}

.sale {
    background-color: #f9f9f9;
    border-radius: 5px;
    padding: 20px;
    margin-bottom: 20px;
}

.sale h3 {
    font-size: 20px;
    margin: 0;
    color: #333;
}

.sale p {
    margin: 5px 0;
    color: #666;
}

.sale ul {
    list-style: none;
    padding: 0;
    margin: 10px 0;
}

.sale ul li {
    margin-bottom: 5px;
}

.sale ul li:last-child {
    margin-bottom: 0;
}

/* Estilos del footer */
footer {
    background-color: #333;
    color: #fff;
    padding: 20px 0;
    text-align: center;
}

footer p {
    margin: 0;
}

/* Estilos del formulario de suscripción */
footer form {
    margin-top: 10px;
}

footer input[type="email"] {
    padding: 10px;
    width: 200px;
}

footer input[type="submit"] {
    padding: 10px 20px;
    background-color: #666;
    border: none;
    color: #fff;
    cursor: pointer;
    transition: background-color 0.3s;
}

footer input[type="submit"]:hover {
    background-color: #555;
}


    </style>
</head>
<body>
    <!-- Encabezado -->
    <header>
        <div class="container">
            <h1>Tienda de Artesanías</h1>
            <nav>
                <ul>
                    <li><a href="index.html">Inicio</a></li>
                    <li><a href="productos.html">Productos</a></li>
                    <li><a href="#">Ventas</a></li>
                    <li><a href="#">Contacto</a></li>
                    
                </ul>
            </nav>
        </div>
    </header>

    <!-- Sección de Ventas -->
    <section id="sales">
        <div class="container">
            <h2>Ventas</h2>
            <div class="sale">
                <h3>Número de Pedido: #123456</h3>
                <p>Fecha de Compra: 28/05/2024</p>
                <ul>
                    <li>Alebrije de Pantera - $200.00 NEARS</li>
                    <li>Canastas de Palma - $25.00 NEARS</li>
                    <!-- Agrega más productos si es necesario -->
                </ul>
                <p>Total de la Compra: $225.00 NEARS</p>
            </div>
            <!-- Repite este bloque para más ventas -->
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <p>Suscríbete para recibir ofertas especiales</p>
            <!-- Aquí iría el formulario de suscripción -->
        </div>
    </footer>
</body>
</html>



### <h2>CREACION DE PRUEBAS UNITARIAS</h2>

Pruebas en typescript 

// product.ts
export class Product {
    constructor(public id: string, public name: string, public price: number) {}

    // Método para calcular el precio total de cierta cantidad de productos
    calculateTotalPrice(quantity: number): number {
        return this.price * quantity;
    }
}

// sale.ts
import { Product } from './product';

export class Sale {
    constructor(public product: Product, public quantity: number) {}

    // Método para calcular el subtotal de una venta
    calculateSubtotal(): number {
        return this.product.price * this.quantity;
    }
}


Pruebas utilizando jest

// product.test.ts
import { Product } from './product';

describe('Product', () => {
    it('should calculate total price correctly', () => {
        const product = new Product('p001', 'Product A', 10);
        const totalPrice = product.calculateTotalPrice(3);
        expect(totalPrice).toBe(30); // 10 * 3 = 30
    });
});

// sale.test.ts
import { Product } from './product';
import { Sale } from './sale';

describe('Sale', () => {
    it('should calculate subtotal correctly', () => {
        const product = new Product('p001', 'Product A', 10);
        const sale = new Sale(product, 3);
        const subtotal = sale.calculateSubtotal();
        expect(subtotal).toBe(30); // 10 * 3 = 30
    });
});




### <h2>EJECUTAR PRUEVAS</h2>

Ejecución de las pruebas mencionadas anteriormente 

![image](https://github.com/SistemasTecTlaxiaco/timshop3.0/assets/124282290/78e232c0-64ae-4ddb-939f-18d57b58553d)






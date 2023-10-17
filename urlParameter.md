// JSON makes URL parameter

```js
import JSONExtend from "@aierse/json-extend";

const json = {
    id: "test",
    password: "test",
    phone: "010-1234-5678",
}


// JSON makes URL parameter
// Be careful, It doesn't include ?
const param = JSONExtend.urlParameter(json, [null, undefined, ""]);
/* id=test&password=test&phone=010-1234-5678 */

```
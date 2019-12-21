**Variables:**
- ipAddress: `string`
- port: `number` 
- size: `number`

**Methods:**
- constructor(`ipAddress: string, port: number`)
- `public` toString(): `string`
- `public` toNumber(): `number`
- `static` fromJSON(`json: { ipAddress: string, port: number }`): `NodeId`
- `static` fromString(`string: string`): `NodeId`
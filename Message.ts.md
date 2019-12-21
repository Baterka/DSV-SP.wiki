Message transferred between Nodes over WebSocket.

**Variables:**
- action: `string`
- payload: `any`

**Methods:**
- constructor(`action: string, payload: {} = {}`)
- `public` toJSON(): `{action: string, payload: {}}`
- `static` makeMessage(`string: string`): `Message`
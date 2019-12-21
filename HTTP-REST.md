All endpoints **require** and **respond** with media type `application/json`.
## **GET /** - Overview
**Description:**
All main information about Node.
**Request:**
```javascript
<empty>
```
 **Response:**
```javascript
{
	node: string<NodeId>,
	rightNode: string<NodeId>,
	variable: any,
	signedIn: boolean,
	leader: boolean,
	circleHealthy?: boolean,
	slaves?: string<NodeId>[]
}
```
	
## **GET /variable**
**Description:**
Get variable saved in Node.
**Request:**
```javascript
<empty>
```
 **Response:**
```javascript
{
	success: boolean,
	error?: string,
	variable?: any
}
```
 
## **POST /variable**
**Description:**
Set variable into Node
**Request:**
```javascript
{
	variable: any,
	fromId?: string<NodeId>
}
```
 **Response:**
```javascript
{
	success: boolean,
	error?: string,
	variable?: any
}
```
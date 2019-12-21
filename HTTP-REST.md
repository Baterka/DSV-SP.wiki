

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
Set variable into Node.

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

## **GET /signin**
**Description:**
Sign-in Node what was not Signed-in already into ring.

**Request:**
```javascript
<empty>
```
 **Response:**
```javascript
{
	success: boolean,
	error?: string,
}
```

## **GET /signout**
**Description:**
Sign-out Node what was not Signed-out already out of ring.

**Request:**
```javascript
<empty>
```
 **Response:**
```javascript
{
	success: boolean,
	error?: string,
}
```
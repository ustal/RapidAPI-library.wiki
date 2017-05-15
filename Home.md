Examples

Vendor side:

`{
    "param": "value",
    "id": "postId",
    "param2": {
        "id": "commentId",
        "param3": "value3",
        "param4": "value4"
    }
}`


use next metadata

{
"name": "param",
},
{
"name": "postId",
"vendorName": "id"
},
{
"name": "param3",
"wrapName": "param2"
},
{
"name": "commentId",
"vendorName": "id",
"wrapName": "param2"
}
// commentId -> renamed to "id". And move into "param2".
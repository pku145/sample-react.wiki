 $('#myModal').on('show.bs.modal', function (event) {})


var arr1 = {1:{
		"id":1,
    "name": "root",
     "members": [4,3],
     "children": []
},2: {
    "id":2,
    "name": "root",
     "members": [5],
     "children": []
}, 3:{
   "id":3,
    "name": "root",
     "members":[2],
     "children": []
},4: {
    "id":4,
    "name": "root",
     "members":[],
     "children": []
},
5:{
    "id":5,
    "name": "root",
     "members":[],
     "children": []
}};



var root2 = {
   "id":1,
   "name": "root",
   "members": [4,3],
   "children": []
   }
// Define root
var root1 = {
   "id":1,
   "name": "root",
   "members": [4,3],
   "children": [
     {
       "id":4,
       "name": "root",
       "members":[]
     },
     {
       "id":3,
       "name": "root",
       "members":[2],
       "children": [
         {
           "id":2,
           "name": "root",
           "members":[5],
           "children": [
             {
               "id":5,
               "name": "root",
               "members":[],
             }
           ]
         }
       ]
     }
  ]
}

var getChildren = function(root, arr){
	
   	if(root.members.length > 0) {
    
      
    	for(var j = 0; j < root.members.length; j++) {
      			if(arr[root.members[j]].members.length > 0) {
            
            	root.children.push(getChildren(arr[root.members[j]],arr))
            } else {
            	root.children.push(arr[root.members[j]]);
               delete arr[root.members[j]]
            }
       }
    } 
   return root;
}
console.log(getChildren(root2,arr1));

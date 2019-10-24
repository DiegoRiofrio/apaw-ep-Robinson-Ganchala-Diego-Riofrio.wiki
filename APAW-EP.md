Descripción de la práctica:
Robinson Ganchala
1. POST /v0/sponsors request:{name, amount, type}
2. GET /v0/guitar-players/{id} response:{id, name, surname, hasOwnerGuitar, phone}
3. GET /v0/comments response:[{id, positive, description}]
4. DELETE /v0/comments/{id}
5. PUT /v0/sponsors/{id}/type request:{type}
6. PATCH /v0/guitar-players/{id} resquest:{name:new-name, phone:new-pone}
7. GET /v0/guitar-contests/{id}/guitar-players
Composite: Sponsor
Publish: Cada vez que se añade un nuevo sponsor
Arquitectura: layers

Diego Riofrio
1. POST /v0/guitar-players/ request:{name, surname, hasOwnerGuitar, phone}
2. POST /v0/guitar-contests
3. GET /v0/sponsors/{id} response:{id, name, surname, amount, type}
4. DELETE /v0/sponsors/{id}
5. PUT /v0/guitar-players/{id}/surname request:{surname}
6. PATCH /v0/sponsors resquest:{[{id:id, name:new-name},{id:id, name:new-name},...}
7. GET /v0/guitar-contests/{id}/jury/veredict
Builder: Jury
Publish: Cada vez que se añade GuitarPlayer
Arquitectura: layers


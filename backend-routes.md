# Backend routes
## HTML
* `GET / StaticPagesController#root`
## API Endpoints
### users
* `GET /api/patients` - returns patients index
* `GET /api/patients/:id` - returns patients show 
* `POST /api/patients` - sign up a patient
* `UPDATE /api/patients/:id` - updates a patient
* `DELETE /api/patients/:id` - delete a specific patient
### cards
* `GET /api/cards` - returns cards index
* `GET /api/patients/:patient_id/cards` - returns card for a specific patient 
* `POST /api/patients/:patient_id/cards` - add a card for a specific patient
* `UPDATE /api/patients/:patient_id/cards` - updates card for a specific patient
* `DELETE /api/patients/:patient_id/cards` - deletes card for a specific patient
### recs
* `GET /api/cards` - returns recs index
* `GET /api/patients/:patient_id/recs` - returns doctor recommendation for a specific patient 
* `POST /api/patients/:patient_id/recs` - add a recommendation for a specific patient
* `UPDATE /api/patients/:patient_id/recs` - updates recommendation for a specific patient
* `DELETE /api/patients/:patient_id/recs` - deletes recommendation for a specific patient
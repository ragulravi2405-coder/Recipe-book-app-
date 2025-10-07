@app.route('/search', methods=['POST']) 
75 def search(): ingredients request.form['ingredients'] 
dietary_preferences = request.form.getlist('preferences') 
country request.form["country"]
#Edamam API URL api url = 'https://api.edamam.com/search' params = { 76 77 78 79 80 81 87 83 84 85 86 871 88 89 } 90 91 92 'q': ingredients,
'app_id': os.getenv('EDAMAM_API_ID'), app_key': os.getenv('EDAMAM_API_KEY"), 
'health': dietary_preferences,
'cuisineType': country response requests.get(api_url, params-params) data response.json()
Type a query: (field: 'value')
activationStatus: "0" 
registeredDate: "January 17, 2025 at 17:09:51 PM" 
id: ObjectId('681491f779b1581deed78568*) 
username: "Elishama" Elishama: "Elishama" 
email: "elishama.nyeche@student.lab.fi" 
elishama.nyeche@student.lab.fi: 
"elishama.nyeche@student.lab.fi" 
password: "Elishama" activationStatus: "0"
registeredDate: "May 02, 2025 at 10:35:51:AM"

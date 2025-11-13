# **Deployment**
1. Created a project in google cloud console c
2. Enabled VisionAPI
3. Cloned the GitHub repository in cloud shell terminal
4. Used gcloud app deploy and then gcloud app browse

**## Index.html**
The following code starts the html form. action="/upload" specifies where the form data will be sent. The form is submitted using the POST method. enctype="multipart/form-data" encodes the form data before it is sent to /upload. <input type="file" name="image" accept="image/*" required> is the file input section. "<input type =file" allows the user to select a file to upload from finder. name = "image" is the reference for the file when it is sent to the server side. When the finder or the local system file pops up, accept="image/*"  filters the file so that only images appear for the user to upload. required> ensures something is uploaded before submitting the form. <button type="submit">Upload Image</button> is the button the user clicks to submit the form and trigger the javascript. <div id="results"></div> creates a div element with the id "results, which is what the javascript uses to display the label detection results.

<img width="527" height="81" alt="Screenshot 2025-11-11 at 12 21 06 PM" src="https://github.com/user-attachments/assets/a48379f7-fc3d-47ce-8a85-b81717e9cb92" />


"document.querySelector('form').addEventListener('submit', async (event) =>" is an event listener that is triggered when the user clicks submit. "event.preventDefault()" stops the browser from reloading the page. "const formData = new FormData(event.target)" This creates a FormData object, collects the uploaded image file, encodes it into the multipart/formdata and prepares it for a network request. "const response = await fetch('/upload'" {method: 'POST', body: formData } starts the network request using fetch. It sends the formdata object to /upload. Await pauses until a response is sent back.

<img width="567" height="148" alt="Screenshot 2025-11-11 at 2 23 50 PM" src="https://github.com/user-attachments/assets/dfee12ae-a05d-43ec-aecb-11f720a9320a" />

"const data = await response.json();" parses the response into a json object. "const resultsDiv = document.getElementById('results');" this gets a reference to the "results" div container, which is where the labeled objects are displayed. If the data object returned contains a property named "labels", then "resultsDiv.innerHTML = \<h2>Detected Labels:</h2><ul>${data.labels.map(label =\> \`<li>${label}</li>`).join('')}</ul>`" iterates over the labels and creates a list of strings. If the data.labels condition fails, an error message is displayed.

<img width="825" height="148" alt="Screenshot 2025-11-11 at 2 32 53 PM" src="https://github.com/user-attachments/assets/5a47740e-5594-4f42-bcbc-e92662f8b5c3" />

**### Index.js**
Express is initiated and is assigned to the app variable. The Google Cloud Vision API is imported and "const client = new ImageAnnotatorClient()" creates an instance of the Vision API client. The Multer library is imported and assigned to the upload variable. Multer receives the multipart/form data, processes it and attaches it to the Express request object. "const PORT = process.env.PORT || 8080" sets the port to one that is determined by the cloud, if it is false, the port defaults to 8080. "limits: { fileSize: 5 * 1024 * 1024 }," limits the size of the incoming file.

<img width="559" height="309" alt="Screenshot 2025-11-11 at 7 43 24 PM" src="https://github.com/user-attachments/assets/4de9bdbc-84a6-4735-942b-3e51efd35a67" />


 "app.get('/', (req, res) =>" receives the http request and triggers the callback function "res.sendFile(path.join(__dirname, 'public', 'index.html'" finds index.html and sends it back to the browser."app.post('/upload', upload.single('image'), async (req, res)" tells the server to listen for data being submitted via POST to the /upload address. The multer variable upload looks for the "image" file, processes it and attaches to req.file. If the condition req.file fails, an error is sent. In the try block, the server packages the image's content into a structure required by Google cloud. Then the content is sent to google's servers via client.labelDetection. Once the response is sent, the response is assigned to the variable result.
 
<img width="521" height="293" alt="Screenshot 2025-11-12 at 1 32 49 AM" src="https://github.com/user-attachments/assets/27ff359c-37a6-47f9-810e-42717aaf4327" />


The result object, which was returned from the Vision API, contains an array of labeled objects under the property labelAnnotations.The .map method iterates over the label object and extracts the text string. So a new array named labels is created, containtinly only the text descriptions."res.json({ labels });" creates the json object and sends a response to the client which will be displayed as "{"labels":["Sleeve","Collar","Formal wear","Eyewear","Vision Care","Blazer","Outerwear","Standing","Pocket","Fashion"]}" for a sample image. The catch block triggers if an error occurs and sends an error response to the client.


<img width="577" height="116" alt="Screenshot 2025-11-12 at 1 22 09 PM" src="https://github.com/user-attachments/assets/53a1db9a-4c65-4f4c-957c-6aa9a3d0edbe" />


###Package.json

<img width="770" height="366" alt="Screenshot 2025-11-13 at 12 32 58 AM" src="https://github.com/user-attachments/assets/6a6cb0ad-b4d4-433d-91d0-0261cb95d650" />

### app.yaml
<img width="523" height="49" alt="Screenshot 2025-11-13 at 12 34 11 AM" src="https://github.com/user-attachments/assets/60a3751e-3194-46d6-a334-d7368799112e" />


# Project Proposal: Neuro-Optical Technologies Web Application

[System Design](https://excalidraw.com/#json=6UVaBVVLoMC_PqjuPWgWJ,U8O9yg7rp9mZwGsparbiRw)

## Overview
We propose to develop a web-based application for **Neuro-Optical Technologies**, a company focused on offering advanced image processing capabilities to its users. The web application will allow users to either upload their images or fetch them directly from their Facebook accounts. Once the images are obtained, users can apply various analyses and transformations, such as sentiment analysis, optical character recognition (OCR), image labeling, and more. The backend will leverage **Google Cloud Vision API** to handle image processing, while **Google Firestore** will manage data storage and user-related operations.

## Functionalities
Our platform will provide users with multiple functionalities to enhance and analyze their images, including:

1. **Sentiment Analysis**: Users can gauge the emotions portrayed in their photos. This could be useful for those interested in understanding the general sentiment of images, such as selfies or group photos.
   
   *Example*: A user uploads a picture of their recent event, and the system analyzes the facial expressions to identify whether the mood is happy, sad, or neutral.

2. **OCR Detection (Optical Character Recognition)**: This feature will extract text from images. Users can convert handwritten or printed text into editable formats.
   
   *Example*: A student uploads a photo of handwritten notes, and the system converts them into a typed text document for easier editing and sharing.

3. **Image-to-Text Conversion**: The system will describe the content of the image using natural language processing. This can be useful for creating image descriptions for accessibility purposes.
   
   *Example*: A user uploads an image, and the system generates a sentence like "A cat sitting on a windowsill looking outside."

4. **Image Labeling**: The system automatically detects objects in an image and labels them. Users can understand the content of an image at a glance.
   
   *Example*: A user uploads a nature photo, and the system labels objects such as "trees," "mountain," and "river."

5. **Find Dominant Colors**: This feature extracts the most dominant colors present in the image.
   
   *Example*: A user uploads a fashion photo, and the system highlights the dominant colors, such as "red," "blue," or "green."

6. **Image-to-Emoji Conversion**: For more creative use, users can convert the content of their images into a sequence of emojis that best represent the visual content.
   
   *Example*: A photo of a dog playing fetch may result in emojis like 🐕🎾🏞️.

7. **Story Generator**: Users can generate a creative story based on the image content. This is especially useful for content creators and bloggers who need inspiration for storytelling.
   
   *Example*: A picture of a family gathering may generate a story like "A beautiful family reunion during the holiday season, filled with joy and laughter."

## System Workflow

### 1. Image Upload/Fetch Process:
- Users can either:
  - Directly upload images from their device, or
  - Enter their Facebook ID to allow the system to fetch their photos using the **Facebook API**.
- The application will handle secure authentication and authorization using OAuth for Facebook, ensuring that user data is protected.

### 2. Image Processing:
- Once the image is uploaded or fetched, users can choose one or more of the available image analysis options.
- The backend will send the image to the **Google Cloud Vision API**, where the selected transformations will be processed.
  - For **sentiment analysis**, the API will detect faces and classify facial expressions.
  - For **OCR** and **image-to-text** tasks, the API will extract and interpret text data.
  - For **image labeling**, the API will detect objects and scenes present in the photo.
  - For **dominant color** extraction, the API will provide a palette of colors representing the image’s most prominent hues.
   
### 3. Displaying Results:
- Once the API processes the image, the results (such as sentiment data, extracted text, labels, etc.) will be displayed on the web interface.
- Users will be able to view the results in a user-friendly manner, download them, or perform further actions like sharing.

## Tech Stack
The tech stack for this project will consist of:

- **Frontend**: 
  - **ReactJS** will be used for building a responsive and dynamic user interface.
  - **HTML5/CSS3/JavaScript** to enhance the overall user experience with animations and design elements.
  
- **Backend**:
  - **Node.js** for handling API requests and communication with third-party services.
  - **Express** framework to manage routes and middleware for a scalable server architecture.
  
- **Data Storage**:
  - **Google Firestore** to store user data, image metadata, and logs related to API calls and analysis.
  
- **Third-Party APIs**:
  - **Google Cloud Vision API** for all image processing tasks.
  - **Facebook Graph API** for fetching images from user accounts (upon their authorization).
  
- **Hosting**:
  - We will deploy the project using platforms like **Vercel** for the frontend and **Render** or **Heroku** for the backend.

## Future Enhancements
- **Batch Processing**: Allow users to process multiple images simultaneously.
- **User Accounts**: Implement user authentication and profile management so that users can save their results for later access.
- **Advanced Image Filters**: Implement custom image filters and editing options like cropping, resizing, and applying effects before analysis.

## Example Workflow
1. **User logs in** using their Facebook account and grants permission to access their photos.
2. **System fetches photos** from the user’s Facebook profile.
3. The user selects an image for **sentiment analysis** and **OCR detection**.
4. The **Google Cloud Vision API** processes the image and provides the sentiment data and extracted text.
5. The **results are displayed**, and the user can download the output or perform additional actions such as generating a story.

## Conclusion
This project aims to deliver an intuitive and feature-rich platform that leverages modern cloud technologies to provide advanced image analysis tools for users. With scalable architecture, secure data management, and a wide array of functionalities, the Neuro-Optical Technologies web application will offer a seamless experience for users with diverse needs.

##Flow Diagrms (UI Demo):

<img width="1238" alt="Screenshot 2024-10-24 at 9 38 44 AM" src="https://github.com/user-attachments/assets/9037c0c8-3aad-4617-88b3-202ddf4292cc">

<img width="580" alt="Screenshot 2024-10-24 at 9 39 07 AM" src="https://github.com/user-attachments/assets/eea1697a-7aad-4754-aef7-47b1712c8c76">

<img width="1117" alt="Screenshot 2024-10-24 at 9 39 31 AM" src="https://github.com/user-attachments/assets/e075f1af-6fbf-4cee-be36-d81ed642b318">




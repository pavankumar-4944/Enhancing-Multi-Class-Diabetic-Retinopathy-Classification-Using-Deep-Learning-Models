Enhancing Multi- Class Diabetic Retinopathy Classification Using Deep Learning Models

This project focuses on developing a robust Deep Learning–based system to automatically detect and classify Diabetic Retinopathy (DR) from retinal fundus images. Diabetic Retinopathy is a leading cause of vision impairment, and early detection plays a critical role in preventing severe complications. The system is designed to assist healthcare professionals by providing accurate, consistent, and scalable screening support through automated image analysis.

The model performs multi-class classification, categorizing retinal images into five severity levels: No_DR, Mild, Moderate, Severe, and Proliferative DR. To achieve high performance, multiple Convolutional Neural Network (CNN) architectures such as Xception, EfficientNetB7, VGG16, and MobileNet were implemented and evaluated. Among them, the Xception model demonstrated superior performance with high accuracy, precision, recall, and AUC, making it the final selected model for deployment.

A comprehensive image preprocessing pipeline was implemented to improve model generalization and robustness. This includes resizing images to a uniform shape, normalization of pixel values, and advanced enhancement techniques like Contrast Limited Adaptive Histogram Equalization (CLAHE). Data augmentation methods such as rotation, flipping, and zooming were applied to handle class imbalance and increase dataset diversity, enabling the model to learn more effectively from limited medical data.

To enhance trust and interpretability, the project integrates Grad-CAM (Gradient-weighted Class Activation Mapping) for visual explainability. This technique highlights the important regions of the retina that influence the model’s predictions, helping users understand how decisions are made. Such transparency is crucial in medical applications where interpretability is as important as accuracy.

The system is deployed using the Flask web framework, allowing users to upload retinal images through a simple interface and receive real-time predictions along with visual explanations. This makes the solution practical, user-friendly, and suitable for real-world healthcare environments, including remote screening and telemedicine applications.

Overall, this project demonstrates the effective use of Deep Learning, computer vision, and explainable AI to build a reliable and scalable solution for early detection and classification of Diabetic Retinopathy.

Welcome to the Transplant-Automation wiki!

/——///-/————///———-//——///-///—-//

To help evaluate your high-level architecture (HAD) diagram and ensure it aligns with the on-premises solution requirements for the migration to Azure, here are some key points to consider based on the architecture you’ve shared:
	1.	Document Upload and Format Validation:
	•	Azure Web App and Azure Blob Storage: The setup looks appropriate for handling document uploads. Make sure your web app can perform format validation (TIFF, PDF) before sending data to the APIs. You may also consider Azure Logic Apps or Functions to automate any validation process if needed.
	2.	API Apps and Data Processing:
	•	API Apps 1 and 2 seem well-defined to handle specific tasks such as document scanning, page selection, and OCR. Ensure that the OCR functionality meets your requirements for contour detection, QR code scanning, and scaling. Azure Cognitive Services (OCR) is a good fit for this, along with Azure Machine Learning if any custom CNN models need to be applied for classification tasks.
	3.	Data Extraction and Field Processing:
	•	For tasks like field extraction and format classification, Azure Cognitive Services and Azure Machine Learning are suitable. These tools can be used to apply CNN models or other ML algorithms for image classification and data extraction.
	4.	Data Validation:
	•	Azure Machine Learning or custom logic within your API Apps could handle data validation, ensuring that business rules are applied before data is submitted to storage. You could also incorporate Azure Functions for lightweight, event-driven validation.
	5.	API Integration and User Interaction:
	•	The API Management layer and the Azure Front Door with WAF setup should ensure secure and seamless access to APIs from the user interface. Make sure that this integration supports the required API calls to allow data posting and user interaction.
	6.	Data Persistence:
	•	Storing data in an Azure SQL Database seems like an effective equivalent to your on-premises Facets database. Ensure that the database structure and access policies comply with business rules for secure data handling.
	7.	Monitoring and Logging:
	•	Azure Monitor, Log Analytics, and Application Insights are correctly set up for monitoring, which should provide the needed observability for logging and tracking performance.
	8.	Identity Management:
	•	Azure AD B2C is well-suited for handling user identity and access, particularly if your users need to interact with the UI for document submission and review.

Additional Considerations:

	•	Security: Ensure that all services, particularly those handling sensitive data, have the appropriate security measures in place (e.g., encryption, role-based access control).
	•	Scalability: Verify that your architecture can scale as needed, especially with services like Azure SQL, which may require configurations for higher loads.
	•	Redundancy: Consider adding redundancy or backup options for key components to ensure high availability.

This architecture appears to meet your on-premises solution goals for document processing, OCR, data extraction, and API integration. Let me know if you want to explore specific Azure services or need further adjustments based on your on-premises setup.
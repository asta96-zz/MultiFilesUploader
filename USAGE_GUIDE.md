# Multi-File Uploader Control - Comprehensive Usage Guide

## Table of Contents
1. [Overview](#overview)
2. [Features](#features)
3. [Prerequisites](#prerequisites)
4. [Installation Guide](#installation-guide)
5. [Configuration](#configuration)
6. [Using the Control](#using-the-control)
7. [Technical Details](#technical-details)
8. [Troubleshooting](#troubleshooting)
9. [Best Practices](#best-practices)
10. [FAQ](#faq)

---

## Overview

The **Multi-File Uploader** is a PowerApps Component Framework (PCF) control designed for Microsoft Dynamics 365 and Model-Driven PowerApps. It provides an enhanced user interface for uploading multiple files simultaneously to any entity that supports Notes (annotations).

**Key Highlights:**
- Upload multiple files in a single operation
- Intuitive drag-and-drop interface
- Modern, responsive UI design
- Files stored as annotations in Dynamics 365
- Compatible with any entity that has Notes enabled

**Control Information:**
- **Namespace:** dksk
- **Control Name:** _fileuploader
- **Version:** 0.0.24
- **Type:** Standard PCF Control

---

## Features

### 1. Multiple File Upload
Upload multiple files simultaneously instead of one at a time using the standard Dynamics 365 interface.

### 2. Drag-and-Drop Support
Simply drag files from your file explorer and drop them into the designated area for quick uploads.

### 3. File Browsing
Traditional file browser dialog for users who prefer the classic file selection method.

### 4. Visual File List
See all selected files before uploading, with the ability to review your selection.

### 5. Batch Operations
- **Upload Button**: Upload all selected files at once
- **Reset Button**: Clear the current file selection and start over

### 6. Storage Integration
Files are automatically stored as annotations (notes) in Dynamics 365, maintaining full compatibility with the platform's document management system.

### 7. Responsive Design
Modern, clean interface that adapts to different screen sizes and follows Microsoft's design guidelines.

---

## Prerequisites

Before installing and using the Multi-File Uploader control, ensure you have:

### System Requirements
- Microsoft Dynamics 365 (Online) or PowerApps environment
- Entity with **Notes (annotations)** enabled
- System Administrator or System Customizer security role
- Modern web browser (Chrome, Edge, Firefox, Safari)

### Permissions Required
- Ability to import solutions
- Form customization privileges
- Entity customization privileges (to enable Notes if needed)

---

## Installation Guide

### Step 1: Download the Solution

1. Navigate to the [Releases Page](https://github.com/asta96/MultiFilesUploader/releases/tag/v1.0)
2. Download the **managed solution** package (uploader.zip)
3. Save the file to your local computer

### Step 2: Import the Solution

1. Sign in to your Dynamics 365 environment
2. Navigate to **Settings** > **Solutions** (or access via the maker portal at [https://make.powerapps.com](https://make.powerapps.com))
3. Click **Import** from the command bar
4. Click **Browse** and select the downloaded solution file
5. Click **Next** and follow the import wizard
6. Wait for the import to complete successfully

### Step 3: Verify Installation

1. After import completes, open the **Solutions** area
2. Locate the **Uploader** solution in the list
3. Open it and verify that the **_fileuploader** control is present

---

## Configuration

### Enable Notes on Your Entity

If your entity doesn't have Notes enabled:

1. Navigate to **Settings** > **Customizations** > **Customize the System**
2. Expand **Entities** and select your target entity
3. In the **Communication & Collaboration** section, check **Notes**
4. **Save** and **Publish** the entity

### Add the Control to a Form

1. **Open the Form Editor:**
   - Navigate to your entity (e.g., Account, Contact, or custom entity)
   - Select **Forms**
   - Choose the form you want to customize (usually the main form)

2. **Select or Add a Field:**
   - You can use an existing **Single Line of Text** field
   - Or create a new field specifically for the uploader
   - The field's data won't store file content (files are stored as annotations)

3. **Change the Control:**
   - Click on the field in the form designer
   - In the **Field Properties** panel, click **Controls**
   - Click **Add Control**
   - Select **_fileuploader** from the list
   - Click **Add**

   ![Control Selection](https://github.com/asta96/MultiFilesUploader/blob/main/imagesRef/upload.file1.png)

4. **Configure Control Visibility:**
   - Set the control to display on **Web**, **Phone**, and/or **Tablet** as needed
   - Select **_fileuploader** as the default control for your target platforms

5. **Save and Publish:**
   - Click **Save**
   - Click **Publish** to make the changes live

---

## Using the Control

### Opening a Record

1. Navigate to your Model-Driven App
2. Open any record where you've configured the Multi-File Uploader control
3. You'll see the uploader interface on the form

![Control Interface](https://github.com/asta96/MultiFilesUploader/blob/main/imagesRef/upload.file2.png)

### Interface Overview

The control consists of two main sections:

#### Left Panel (Control Buttons)
- **Choose Files to Upload** (blue button): Opens file browser dialog
- **Upload** (gray button): Uploads all selected files
- **Reset** (gray button): Clears the current selection

#### Right Panel (Drop Zone)
- **Drag-and-drop area**: Shows "or drop files here..." watermark
- **File list**: Displays selected files before upload

### Method 1: Using File Browser

1. Click the **"Choose Files to Upload"** button
2. A file browser dialog will open
3. Select one or multiple files (hold Ctrl/Cmd to select multiple)
4. Click **Open**
5. Selected files will appear in the right panel
6. Click **Upload** to upload all files
7. Wait for the confirmation message

### Method 2: Using Drag-and-Drop

1. Open your file explorer/finder
2. Select the files you want to upload
3. Drag them to the drop zone (right panel with dashed border)
4. Release the mouse button to drop the files
5. Selected files will appear in the file list
6. Click **Upload** to upload all files
7. Wait for the confirmation message

### Managing Your Selection

**Adding More Files:**
- You can repeat either method to add more files to your selection
- New files will be added to the existing list

**Clearing Selection:**
- Click the **Reset** button to clear all selected files
- The watermark will reappear
- You can start a new selection

**Uploading:**
- Click **Upload** when ready
- A confirmation message will show: "uploaded X number of files as attachments"
- Files are cleared automatically after successful upload
- Check the **Notes** section to see uploaded files

---

## Technical Details

### Architecture

The control is built using:
- **PowerApps Component Framework (PCF)**
- **TypeScript** for component logic
- **CSS** for styling
- **Dynamics 365 Web API** for data operations

### File Storage

Files are stored as **annotation** records in Dynamics 365:
- **Entity Type:** annotation
- **Document Body:** Base64-encoded file content
- **Related Fields:** filename, filesize, mimetype, subject
- **Parent Relationship:** Linked to the current record via objectid

### API Features Used

- **WebAPI:** For creating annotation records
- **Utility:** For framework utilities
- **FileReader API:** For reading file contents
- **Base64 Encoding:** For file data conversion

### Supported File Types

The control accepts all file types supported by Dynamics 365 annotations, including but not limited to:
- Documents: .pdf, .docx, .xlsx, .pptx, .txt
- Images: .jpg, .png, .gif, .bmp
- Archives: .zip, .rar
- Other: Any file type with a valid MIME type

### File Size Limitations

File size limits are governed by:
1. **Dynamics 365 System Settings:** Check your organization's maximum upload size
   - Navigate to **Settings** > **Administration** > **System Settings** > **Email** tab
   - Review **Maximum file size for attachments**
2. **Browser Limitations:** Modern browsers handle large files efficiently
3. **Network Constraints:** Upload speed depends on your connection

---

## Troubleshooting

### Control Not Appearing

**Symptoms:** The control doesn't show on the form after configuration

**Solutions:**
1. Verify the solution was imported successfully
2. Clear your browser cache (Ctrl+Shift+Delete)
3. Hard refresh the page (Ctrl+F5)
4. Ensure you published the form after making changes
5. Check that the control is set as the default for Web platform

### Upload Failing

**Symptoms:** Files don't upload, or error messages appear

**Solutions:**
1. **Check Notes are enabled** on the entity
2. **Verify permissions:** Ensure you have Create privileges on the annotation entity
3. **Check file size:** Ensure files don't exceed the maximum allowed size
4. **Review security roles:** Confirm your role allows annotation creation
5. **Check record state:** Some entities don't allow file uploads on new unsaved records

### No Files Listed After Selection

**Symptoms:** Files don't appear after browsing or drag-drop

**Solutions:**
1. Try using a different browser
2. Check browser console for JavaScript errors (F12)
3. Ensure JavaScript is enabled in your browser
4. Verify no browser extensions are blocking functionality

### Files Not Visible in Notes

**Symptoms:** Upload succeeds but files don't appear in Notes section

**Solutions:**
1. **Refresh the page** after upload
2. Check the **Notes** sub-grid or timeline control
3. Verify annotation entity permissions for reading
4. Ensure the Notes control is present on the form
5. Check if the record was saved before upload (some entities require this)

### Error: "Unable to uploaded video!!"

**Note:** This error message appears for any upload failure, not just videos

**Solutions:**
1. Check your network connection
2. Verify you have Create permissions on annotation entity
3. Ensure the record exists (not a new unsaved record)
4. Check Dynamics 365 service health
5. Review browser console for detailed error messages

---

## Best Practices

### 1. Field Selection
- Create a dedicated **Single Line Text** field named "File Uploader" or similar
- This makes it clear where users should go to upload files
- The field itself doesn't store data, just hosts the control

### 2. Form Design
- Place the control in a prominent location on the form
- Ensure sufficient width (at least 600px recommended)
- Consider placing it in a separate tab for file management

### 3. User Training
- Inform users about the drag-and-drop capability
- Demonstrate the Reset button functionality
- Explain that files are stored as Notes/Attachments
- Show users where to view uploaded files (Notes section)

### 4. File Organization
- Encourage consistent file naming conventions
- The file's name becomes the annotation subject
- Use descriptive filenames for better organization

### 5. Performance Considerations
- Upload files in reasonable batch sizes (avoid hundreds at once)
- Large files may take time to encode and upload
- Consider implementing guidelines for maximum file sizes

### 6. Security
- Leverage Dynamics 365 security roles to control upload permissions
- Configure field security if sensitive data is involved
- Use entity-level permissions to restrict annotation access

### 7. Testing
- Test the control after every Dynamics 365 update
- Verify compatibility with different browsers
- Test with various file types and sizes

---

## FAQ

### Q1: Can I use this control on custom entities?
**A:** Yes! The control works on any entity that has Notes enabled, including custom entities.

### Q2: How many files can I upload at once?
**A:** There's no hard limit in the control itself, but practical limits include browser memory, network speed, and Dynamics 365 API throttling. We recommend batches of 20-50 files for optimal performance.

### Q3: Can I restrict file types?
**A:** The control itself doesn't filter file types. You would need to implement business logic or plugins in Dynamics 365 to restrict file types if needed.

### Q4: Will this work in the mobile app?
**A:** The control is designed for web interfaces primarily. Mobile app support depends on the platform's PCF rendering capabilities. Test in your specific mobile scenario.

### Q5: Can users delete files through this control?
**A:** No, this control only handles uploads. Users should use the standard Notes section to view and delete attachments.

### Q6: Does this control work offline?
**A:** No, file uploads require an active internet connection to communicate with Dynamics 365.

### Q7: Can I customize the appearance?
**A:** The control's appearance is defined in the CSS file (`uploader2.css`). You can modify the source code and rebuild the solution to customize styling, but this requires PCF development knowledge.

### Q8: What happens if upload is interrupted?
**A:** Files are uploaded individually. Successfully uploaded files will be saved, but interrupted uploads will fail. Users will need to retry failed files.

### Q9: Can administrators track who uploaded files?
**A:** Yes, annotation records include standard Dynamics 365 audit fields (Created By, Created On) if auditing is enabled on the annotation entity.

### Q10: Is this control supported by Microsoft?
**A:** This is a community/open-source PCF control. Support is provided through the GitHub repository, not through Microsoft support channels.

### Q11: Can I use this on entity forms that don't support Notes?
**A:** No, the control requires the entity to have Notes enabled, as it stores files as annotation records.

### Q12: Will uploaded files sync with SharePoint?
**A:** Only if you have Dynamics 365 SharePoint integration configured and document management enabled for the entity. Otherwise, files remain in Dynamics 365 annotation storage.

---

## Video Demonstration

For a visual walkthrough of the control in action, please refer to the video demonstration:
[Multi File Uploader Demo Video](https://github.com/asta96/MultiFilesUploader/blob/main/MultiFile%20Uploader.edit2.mp4)

---

## Support and Contributions

### Getting Help
- **Issues:** Report bugs or request features on the [GitHub Issues page](https://github.com/asta96/MultiFilesUploader/issues)
- **Discussions:** Ask questions and share experiences with the community

### Contributing
This is an open-source project. Contributions are welcome:
1. Fork the repository
2. Make your changes
3. Submit a pull request with a clear description of improvements

### License
This project is licensed under the terms specified in the [LICENSE](LICENSE) file.

---

## Additional Resources

### Microsoft Documentation
- [PowerApps Component Framework Overview](https://docs.microsoft.com/powerapps/developer/component-framework/overview)
- [PCF Control Implementation](https://docs.microsoft.com/powerapps/developer/component-framework/implementing-controls-using-typescript)
- [Dynamics 365 Web API Reference](https://docs.microsoft.com/dynamics365/customer-engagement/web-api/about)

### Related Topics
- [Working with Annotations in Dynamics 365](https://docs.microsoft.com/powerapps/developer/data-platform/annotation-note-entity)
- [Enabling Notes on Entities](https://docs.microsoft.com/powerapps/maker/data-platform/enable-notes-on-entities)
- [Form Customization Best Practices](https://docs.microsoft.com/powerapps/maker/model-driven-apps/form-design-best-practices)

---

## Changelog

### Version 0.0.24 (Current)
- Multi-file upload functionality
- Drag-and-drop support
- File browsing capability
- Upload and Reset buttons
- Visual file list display
- Annotation storage integration

---

## Contact

For questions, issues, or contributions, please visit the [GitHub repository](https://github.com/asta96/MultiFilesUploader).

---

**Thank you for using the Multi-File Uploader Control!**

We hope this control enhances your Dynamics 365 experience and improves productivity for your users.

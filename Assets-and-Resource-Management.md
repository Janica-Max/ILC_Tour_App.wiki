# Assets and Resource Management

## 1. Overview

The ILC Virtual Campus Application requires different digital assets to introduce the school and provide an engaging virtual tour experience.

The following table identifies the main assets required for the application.

## 2. Required Assets and File Formats

| No. | Asset Category | Required Assets | Recommended Format | Purpose |
|---|---|---|---|---|
| 1 | School Branding | School logo, application icon, brand graphics | PNG, SVG | Represent the school's identity. |
| 2 | Campus Photography | School buildings, campus surroundings, outdoor areas | JPG, WebP | Introduce the campus environment. |
| 3 | Classroom Photography | Classrooms, computer rooms, learning spaces | JPG, WebP | Show available learning environments. |
| 4 | Teacher Photography | Teacher portraits and profile pictures | JPG, WebP | Introduce teachers and staff. |
| 5 | 360-Degree Content | Panoramic photographs of classrooms and campus areas | Equirectangular JPG | Allow users to explore locations in 360 degrees. |
| 6 | Video Content | School introduction, campus tour, activities, and events | MP4 (H.264) | Present school information through video. |
| 7 | 3D Models | Buildings, classrooms, furniture, and learning objects | GLB, glTF | Support interactive 3D exploration. |
| 8 | UI Assets | Buttons, icons, backgrounds, and illustrations | PNG, SVG, WebP | Improve the application interface. |
| 9 | Audio | Narration, background music, and sound effects | MP3, WAV | Support audio features. |
| 10 | Text Information | School introduction, programs, teacher details, and contact information | TXT, JSON | Display information inside the application. |

## 3. Asset Specifications

| Asset Type | Specifications | 
|---|---|
| School Logo | Transparent PNG or SVG | 
| Normal Photographs | JPG or WebP | 
| 360-Degree Images | Equirectangular projection, 2:1 aspect ratio | 
| Videos | MP4  | 
| 3D Models | GLB or glTF | 
| Icons | SVG, PNG, or WebP | 
| Audio | MP3 or WAV | 

## 4. Asset Collection and Preparation

| Step | Activity | Description | Responsible Team |
|---|---|---|---|
| 1 | Identify Assets | Identify the required photographs, videos, 360-degree images, 3D models, and other resources. | Design and UI/UX |
| 2 | Collect Assets | Gather resources from the school, teachers, staff, and approved sources. | Design and UI/UX |
| 3 | Check Permissions | Confirm permission to use school photographs, teacher portraits, videos, and other materials. | Documentation and Communication |
| 4 | Prepare Assets | Resize, crop, compress, convert, and organize files. | Design and UI/UX |
| 5 | Review Quality | Check image clarity, video quality, file size, and visual consistency. | Design and UI/UX |
| 6 | Technical Verification | Check file compatibility and integration requirements. | Programming and Workflow |
| 7 | Integrate Assets | Add approved assets to the Android application. | Programming and Workflow |
| 8 | Test Assets | Check loading speed, display quality, and application performance. | QR / Testing |

## 5. Asset Storage and Organization

The team should organize project resources using a consistent folder structure.

| Folder | Contents |
|---|---|
| branding/ | School logos, application icons, and brand graphics. |
| images/campus/ | Campus and outdoor photographs. |
| images/classrooms/ | Classroom and learning-space photographs. |
| images/teachers/ | Teacher portraits and profile images. |
| videos/ | School introduction and campus videos. |
| panorama_360/ | 360-degree panoramic images. |
| models_3d/ | 3D models and related resources. |
| audio/ | Narration and sound effects. |
| icons/ | Application icons and UI graphics. |
| fonts/ | Approved font files. |
| documentation/ | Asset records, meeting minutes, bug reports, and progress reports. |

## 6. Video and Large Asset Management

Large multimedia files may increase the application size. The team should consider different storage methods.

| Storage Method | Advantages | Limitations |
|---|---|---|
| Inside the Application | Supports offline access when assets are bundled. | Increases application size. |
| Online Video Hosting | Reduces the application size and allows video updates separately. | Requires internet access. |
| YouTube Links or Embedding | Convenient for school introduction and promotional videos. | Depends on internet availability and YouTube access. |
| Cloud Storage | Makes large resources easier to share and manage. | Requires access permissions and internet access. |

### Proposed Approach

| Asset Type | Proposed Management Method |
|---|---|
| Small Images and Icons | Optimize and include in the application. |
| School Introduction Videos | Consider approved YouTube hosting or another online video service. |
| 360-Degree Images | Use an application-compatible viewing solution and suitable storage. |
| 3D Models | Integrate using a compatible Android 3D rendering solution. |
| Large Original Files | Keep in approved shared storage or Git LFS when necessary. |

## 7. Asset Register

The asset register tracks the collection, preparation, approval, and integration of project resources.

| No. | Asset Name | Category | Format | Responsible Team / Person | Status | 
|---|---|---|---|---|---|
| 1 | ILC School Logo | Branding | PNG / SVG | Design Team | Approved | 
| 2 | Campus Exterior Photos | Photography | JPG / WebP | Design Team | Pending | 
| 3 | Classroom Photos | Photography | JPG / WebP | Design Team | Pending | 
| 4 | Teacher Profiles | Photography | JPG / WebP | Design Team | Pending | 
| 5 | Campus Introduction Video | Video | MP4 | Design Team | Pending | 
| 6 | 360-Degree Campus Images | 360 Content | JPG | Design Team | Pending | 
| 7 | Interactive Classroom Models | 3D Models | GLB / glTF | Design and Programming Teams | Pending | 
### Asset Status Definitions

| Status | Meaning |
|---|---|
| Pending | Asset has not been collected yet. |
| In Progress | Asset is being collected or prepared. |
| Collected | Asset has been obtained. |
| Approved | Asset has been checked and approved for use. |
| Integrated | Asset has been added to the application. |

## 8. Asset Management Responsibilities

| Team | Responsibilities |
|---|---|
| General Design and UI/UX | Identify required visual resources, collect photographs and videos, prepare graphics, and optimize images. |
| Programming and Workflow | Check technical compatibility, integrate assets, organize application resources, and improve performance. |
| Documentation and Communication | Maintain the asset register, record sources and permissions, and update collection progress. |
| QR / Testing | Test integrated assets, identify display problems, and report issues. |


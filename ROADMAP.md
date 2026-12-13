# FaceShift AI — development roadmap

## Product goal
Build a consent-based face transformation tool that starts as a mobile-friendly web app and can later support Windows and macOS desktop workflows. Use only source/reference images with permission and clearly disclose altered video to call participants.

## Current state
- GitHub Pages website with camera preview.
- MediaPipe face landmark and basic expression tracking.
- Local reference-photo preview.
- No actual face replacement is implemented yet.
- No transformed virtual camera output is implemented.
- The former large browser demo link was removed from the page after repeated iPhone download failures.

## Milestone 1 — reliable photo workflow
1. Validate image type, dimensions and file size before processing.
2. Add a source-photo upload and a reference-photo upload.
3. Select a face transformation engine with a clear licence for the intended use.
4. Process locally where practical; otherwise document exactly what is uploaded and where it is processed.
5. Add preview, retry, and save/export controls.
6. Test on iPhone Safari before expanding.

## Milestone 2 — live preview
1. Keep camera capture separate from model loading so camera permission failures are diagnosable.
2. Use a small, device-appropriate model or an explicitly opt-in model download.
3. Add face alignment, identity transformation, expression transfer, and frame-rate controls.
4. Provide a non-AI fallback preview when the device cannot run the model smoothly.

## Milestone 3 — Windows and macOS
1. Package the shared UI in a desktop shell only after the web workflow is stable.
2. Evaluate a local inference backend and supported GPU acceleration.
3. Implement a virtual camera using platform-supported APIs.
4. Test with video-call apps individually; virtual-camera availability does not guarantee every app, account, or OS version will accept it.

## WhatsApp boundary
A website running on iPhone cannot simply replace the camera feed used by the WhatsApp iOS app. Desktop virtual-camera support is a separate future route, and WhatsApp Desktop compatibility must be verified experimentally. Do not promise direct iPhone WhatsApp integration.

## Free-first constraints
- No paid cloud processing or subscription is assumed.
- Prefer local processing and open-source components with compatible licences.
- Any optional cloud processing must be clearly disclosed and disabled by default unless the user opts in.
- Model weights may have separate licensing terms from the software library; check before integrating or distributing them.

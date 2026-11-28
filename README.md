# RobustnessTestTool

A web tool that tests how robust medical image segmentation models are against image disturbances. It applies controlled disturbances such as noise, smoke, glare, lens flare, motion blur and changes in brightness, contrast or sharpness to test images, runs the model under test in a Docker container and compares its predictions with the ground truth using the Dice score.

The tool was developed as part of my Bachelor's thesis in Medical Informatics. The thesis describes the methodology in detail: [Bachelorarbeit.pdf](Bachelorarbeit.pdf).

## How it works

1. A segmentation model is provided as a Docker image that follows the [submission instructions of the ROBUST-MIS challenge](https://www.synapse.org/Portal/filehandle?ownerId=syn18779624&ownerType=ENTITY&fileName=SubmissionInstructions.pdf&preview=false&wikiId=592666).
2. Test images and the matching ground-truth masks are uploaded through the web interface.
3. The user selects the disturbances to apply.
4. The backend creates the disturbed images, runs the model container on them and evaluates the predictions against the ground truth (Dice similarity coefficient).
5. The web interface shows the results.

## Architecture

| Part | Technology | Location |
|---|---|---|
| Web interface | Vue 3, Vite, Chart.js, axios | `webapp/frontend/` |
| Backend | Python, Flask REST API, OpenCV, scikit-image, NumPy | `webapp/backend/` |
| Models under test | Docker containers, managed through the Docker Engine API | built from the submitted images |

## Requirements

- Linux for the backend. On Windows, run the backend in WSL2 (for example the Ubuntu subsystem).
- Docker Engine
- Python 3
- Node.js and npm for the web interface

## Running it locally

Backend (listens on `http://localhost:5000`):

```bash
cd webapp/backend
pip install flask flask-cors numpy opencv-python scikit-image scipy pillow h5py docker requests
python app.py
```

Web interface (Vite development server):

```bash
cd webapp/frontend
npm install
npm run dev
```

The backend needs access to a Docker daemon. `webapp/backend/docker_helper.py` contains the Docker Engine API address that was used during development, so adjust it to your setup.

## Contributing

The project is meant as a foundation that others can extend, for example with further disturbances, metrics or model formats. Issues and pull requests are welcome.

## License

The source code is released under the [MIT License](LICENSE). The thesis PDF and the sample images in `webapp/backend/demo/` and `webapp/backend/storage/Assets/` are not covered by it.

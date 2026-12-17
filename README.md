# Vision VOT Evaluation (`VCTracker`)

This guide explains how to build and run the Docker environment to evaluate and test the `VCTracker` using the VOT toolkit.

## Prerequisites

* [Docker](https://www.docker.com/) installed on your system.
* Ensure you are running the commands from the directory containing the `Dockerfile`.

## 1. Build the Docker Image

From the directory where the `Dockerfile` is located, build the Docker image by running:

```bash
docker build -t vision-vot .
```

## 2. Run the Container

Once the image is built, start the container using the provided script:

```bash
./run_container.bash
```

This will launch the container and automatically link the `vot-workspace`.

## 3. Clean Cache (Optional)

If necessary, remove previous cache and results to avoid corrupted data before running a new evaluation:

```bash
rm -rf cache results
```

## 4. Evaluate the Tracker

Run the evaluation for `VCTracker`:

```bash
vot evaluate -f VCTracker
```

## 5. Generate Analysis Report

Once the evaluation is complete, generate the analysis files:

```bash
vot analysis VCTracker
```

The results will be saved and displayed in the `analysis/` folder.

## 6. Test on a Specific Sequence

To test the tracker on a specific sequence (for example, `ball1`):

```bash
vot test --sequence sequences/ball1 VCTracker
```
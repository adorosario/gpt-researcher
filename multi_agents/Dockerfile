# Use the latest Python image
FROM python:latest

# Set the working directory in the container
WORKDIR /app

# Copy requirements.txt to the working directory
COPY . /app

# Install dependencies from requirements.txt
RUN pip install --no-cache-dir -r requirements.txt

# Open Bash when the container starts
CMD ["bash"]


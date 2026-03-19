FROM python:3.11-slim

# Install Jupyter and common packages
RUN pip install jupyter pandas numpy matplotlib requests

# Create working directory
WORKDIR /workspace

# Expose Jupyter port
EXPOSE 8888

# Start Jupyter notebook
CMD ["jupyter", "notebook", "--ip=0.0.0.0", "--port=8888", "--no-browser", "--allow-root"]

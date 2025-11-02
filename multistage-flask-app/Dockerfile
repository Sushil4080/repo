
# ---------- Stage 1: Build Stage ----------
FROM python:3.11-slim AS builder

# Set work directory
WORKDIR /app

# Install dependencies
COPY app/requirements.txt .
RUN pip install --user -r requirements.txt

# ---------- Stage 2: Runtime Stage ----------
FROM python:3.11-slim

WORKDIR /app

# Copy only necessary files from builder
COPY --from=builder /root/.local /root/.local
COPY app/ .

# Update PATH
ENV PATH=/root/.local/bin:$PATH

# Expose port
EXPOSE 5000

# Start the app
CMD ["python", "app.py"]


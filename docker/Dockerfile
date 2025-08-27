FROM python:3.11.5

# Set the working directory
WORKDIR /moonshot

# Copy the contents of the local moonshot directory into the image
COPY moonshot .

# Install packages
RUN pip install -r requirements.txt

# Copy migration/seeding script
COPY ./script.sh .

# Add execution permission to the script
RUN chmod +x script.sh

# Expose port 8000
EXPOSE 8000

# Start moonshot
CMD ["./script.sh"]
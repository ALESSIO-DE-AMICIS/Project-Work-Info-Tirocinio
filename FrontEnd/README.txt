       function uploadProfilePicture(event) {
            const file = event.target.files[0];
            if (file) {
                const reader = new FileReader();
                reader.onload = function(e) {
                    profileImage = e.target.result;
                    
                    // Aggiorna avatar nella nav
                    const navIcon = document.getElementById('navAvatarIcon');
                    const navImg = document.getElementById('navAvatarImg');
                    navIcon.style.display = 'none';
                    navImg.src = profileImage;
                    navImg.style.display = 'block';
                    
                    // Aggiorna avatar nel dropdown
                    const dropdownIcon = document.getElementById('dropdownAvatarIcon');
                    const dropdownImg = document.getElementById('dropdownAvatarImg');
                    dropdownIcon.style.display = 'none';
                    dropdownImg.src = profileImage;
                    dropdownImg.style.display = 'block';
                };
                reader.readAsDataURL(file);
            }
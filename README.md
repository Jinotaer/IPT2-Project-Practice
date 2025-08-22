# Bukidnon State University Login Page

A modern, responsive login page design for Bukidnon State University, featuring a split layout with university branding on the left and a login form on the right.

## Features

- **Split Layout Design**: Left side showcases university branding with logo, name, mission, and motto
- **Professional Login Form**: Clean, modern form with email and password fields
- **Google Sign-in Integration**: Includes Google sign-in button with authentic Google logo
- **Responsive Design**: Adapts to different screen sizes and devices
- **Modern UI/UX**: Clean typography, smooth transitions, and professional color scheme
- **Accessibility**: Proper form labels and semantic HTML structure
- **Fallback Support**: Includes fallback CSS in case Tailwind CDN doesn't load

## Files Structure

```
├── index.html          # Main HTML file with the login page structure
├── styles.css          # Original CSS styling (alternative to Tailwind)
├── fallback.css        # Fallback CSS for basic styling
├── images/             # Directory containing university logos and background
│   ├── logos/
│   │   ├── buksu-logo-D6kBo6NY.png
│   │   ├── logo1.png
│   │   └── logo2.png
│   └── imgdisplay/
│       ├── homepage-C1JZAkOX.jpg
│       └── building.jpg
└── README.md           # This file
```

## How to Use

1. **Open the page**: Simply open `index.html` in any modern web browser
2. **View the design**: The page will display the complete login interface
3. **Test responsiveness**: Resize your browser window to see how it adapts to different screen sizes

## Design Elements

### Left Side - University Branding
- University logo with circular border and shadow
- University name "Bukidnon State University" in large, bold text
- Mission statement about developing competitive professionals
- Motto "Educate. Innovate. Lead." in blue accent color
- Footer links for Terms of Service, Privacy Policy, and Contact Us
- Background image with dark overlay for better text readability

### Right Side - Login Form
- Welcome header with "Welcome back" title
- Email and password input fields with proper labels
- Primary "Sign In" button in blue
- Divider with "or" text
- Google sign-in button with authentic Google logo
- Links for sign up and forgot password

## Technology Stack

- **HTML5**: Semantic markup structure
- **Tailwind CSS**: Utility-first CSS framework (loaded via CDN)
- **Fallback CSS**: Custom CSS for when Tailwind doesn't load
- **Responsive Images**: Optimized background and logo images

## Color Scheme

- **Primary Blue**: #2563eb (for buttons and links)
- **Dark Blue**: #1e3a8a (for overlays)
- **Text Colors**: Various shades of gray for readability
- **Accent Blue**: #60a5fa (for motto and highlights)

## Typography

- **Font Family**: System fonts with Tailwind CSS fallbacks
- **Font Weights**: Various weights from light to extra bold
- **Responsive Text**: Scales appropriately for different screen sizes

## Responsive Breakpoints

- **Desktop**: Full split layout (default)
- **Tablet**: Stacked layout with optimized spacing
- **Mobile**: Mobile-first responsive design

## Browser Compatibility

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## Customization

To customize this design:

1. **Change colors**: Modify the CSS variables in the `<style>` section or `fallback.css`
2. **Update logo**: Replace the logo file in the `images/logos/` directory
3. **Modify text**: Edit the content in `index.html`
4. **Adjust styling**: Modify the CSS rules in the `<style>` section or `fallback.css`
5. **Change background**: Replace the background image in `images/imgdisplay/`

## Notes

- The design uses Tailwind CSS via CDN for rapid development
- Fallback CSS ensures the page looks good even if Tailwind doesn't load
- All interactive elements have hover states and smooth transitions
- The form is currently for display purposes (no backend functionality)
- The Google sign-in button includes the official Google logo
- Background image is included for a more authentic university feel

## Troubleshooting

If the page doesn't look right:
1. Check that all image files are in the correct directories
2. Ensure internet connection for Tailwind CDN to load
3. The fallback CSS will provide basic styling if Tailwind fails to load
4. Check browser console for any JavaScript errors 
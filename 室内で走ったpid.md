void CourseRun::createCourseL(){
    patterns.push_back(new RunPattern(LINE_TRACE, 30, DISTANCE, 20, 0.7, 0.0, 0.03, 40));//30
    patterns.push_back(new RunPattern(LINE_TRACE, 60, DISTANCE, 560, 0.25, 0.01, 0.03, 60));
    patterns.push_back(new RunPattern(LINE_TRACE, 50, DISTANCE, 120, 0.6, 0.00, 0.05, 60));
    patterns.push_back(new RunPattern(LINE_TRACE, 40, DISTANCE, 80,  0.6, 0.00, 0.05, 60));//ここ変える３０0.55
    patterns.push_back(new RunPattern(LINE_TRACE, 50, DISTANCE, 250, 0.3, 0.01, 0.03, 60));
    patterns.push_back(new RunPattern(LINE_TRACE, 30, DISTANCE, 90, 0.6, 0.0, 0.03, 80));//30
}

void CourseRun::createCourseR(){
    patterns.push_back(new RunPattern(LINE_TRACE, 30, DISTANCE, 20, 0.7, 0.0, 0.03, 40));
    patterns.push_back(new RunPattern(LINE_TRACE, 60, DISTANCE, 200, 0.25, 0.03, 0.03, 60));
    patterns.push_back(new RunPattern(LINE_TRACE, 50, DISTANCE, 180, 0.25, 0.01, 0.05, 60));
    patterns.push_back(new RunPattern(LINE_TRACE, 50, DISTANCE, 220, 0.6, 0.01, 0.045, 60));
    patterns.push_back(new RunPattern(LINE_TRACE, 50, DISTANCE, 140, 0.7, 0.01, 0.04, 60));
    patterns.push_back(new RunPattern(LINE_TRACE, 60, DISTANCE, 260, 0.25, 0.03, 0.03, 60));
    patterns.push_back(new RunPattern(BRAKE, 0, CLOCK, 500));
    patterns.push_back(new RunPattern(LINE_TRACE, 40, DISTANCE, 100, 0.5, 0.0, 0.03, 80));
}